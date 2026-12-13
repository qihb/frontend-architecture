# 第六篇：CI/CD 流水线设计——从代码提交到自动上线

**核心要点：**

- 流水线设计：lint / test / build / deploy 阶段划分、并行化与失败快停
- 平台实战：GitHub Actions / GitLab CI 的缓存策略与构建矩阵
- 构建产物管理：制品库、immutable 部署、sourcemap 管理
- 部署策略：灰度、蓝绿、回滚，Feature Flag 解耦“发布”与“上线”
- 前端特有：CDN 与边缘部署、环境配置注入的正确姿势

**这篇适合谁看：**

- 流水线是从教程抄来的一堆 yml，能跑，但说不清每个 job 为什么在那
- 每次发布都要人工点一遍，回滚靠“把旧代码重新构建一次”
- 要为多个应用、多个环境设计发布体系，又不想上重型平台

## 一、开篇：三个“绿”掩盖的一次白屏

周五 17:40，最后一个 PR 合并。CI 全绿：lint 通过，单测 412 个全过，build 成功。18:10 发布到生产。18:22，客服群里出现“订单详情打不开”。

值班同学打开控制台，看到一行报错：

```text
Failed to fetch dynamically imported module:
https://cdn.example.com/assets/OrderDetail-9f8e7d6c.js
```

`index.html` 引用的是 `OrderDetail-a1b2c3d4.js`。CDN 上没有这个文件。它是上一次构建的产物，这次发布时，清理脚本删掉了所有“非本次产物”。

复盘时更值得记的是三盏绿灯同时亮着：

1. CI 绿，只证明代码能构建成产物。它不证明产物能部署，也不证明产物能自洽地跑起来
2. 发布绿，只证明文件传上去了。它不证明用户拿到的是同一套文件
3. 回滚预案绿，只写在文档里。真出事时才发现，回滚要重新构建，18 分钟

这三个“绿”对应流水线设计的三个不变量。

第一，一次构建，多次部署。产物在构建阶段定型。之后所有环境部署的都是同一份产物，不再重新构建。

第二，产物不可变、可追溯。每个产物有 digest，能反查到 commit、lockfile 和构建环境。旧产物不会被原地覆盖。

第三，发布可回滚，回滚只切一次指针。它是一次操作，耗时以秒或分钟计，不用重走流水线。

大多数团队的流水线只做到了“把 `npm run build` 搬到云上”。这只是远程执行器，离 CI/CD 还有一段距离。

真正的流水线是一条有状态的产线。每个阶段的输出是下一个阶段的输入。任何阶段失败都不会污染下游。任何一个交付过的产物都能原样取回。

## 二、先设计产线，再挑平台

### 1. 四个阶段，三个产物边界

阶段按产物边界切分，不按命令切分。同一个边界内的步骤可以并行。跨边界的必须有明确的输入输出契约。

| 阶段 | 输入 | 输出 | 典型任务 | 失败意味着 |
| --- | --- | --- | --- | --- |
| verify | 源码 | 一份“合格”的判定 | lint、类型检查、单测、构建冒烟 | 代码不该被合并 |
| build | 源码 + 锁文件 | 不可变产物（含 manifest） | 打包、压缩、生成 sourcemap | 代码不该被部署 |
| package | 产物 | 可分发制品（含 digest） | 归档、上传制品库、签名 | 无法追溯与回滚 |
| deploy | 制品 + 环境配置 | 一个生效的版本指针 | 上传、切流、灰度、验证 | 可回滚的线上变更 |

四个阶段里最容易被合并掉的是 package。很多团队 build 完直接 `scp` 到服务器。产物没有名字，没有 digest，没有保留策略。回滚时只能再 build 一次。

把 package 单独拎出来，回滚才能从“重建”变成“取回”。

### 2. PR 流水线和 main 流水线是两个产品

这是本篇最重要的一个判断。一条流水线同时服务两个目标，结果两个都做不好。

| | PR 流水线 | main 流水线 |
| --- | --- | --- |
| 优化目标 | 反馈速度，分钟级 | 可交付性与可回滚性 |
| 跑什么 | 变更相关的 lint、类型、单测、构建、预览环境 | 全量校验、生产构建、制品归档、部署、冒烟 |
| 可以砍什么 | 全量 E2E、跨浏览器矩阵、冷缓存构建 | 不能砍，慢也要跑 |
| 失败处理 | 尽快红，别浪费算力 | 阻断发布，保留现场 |
| 典型时长 | 3～10 分钟 | 10～25 分钟 |

PR 流水线跑全量 E2E，会得到两个后果。PR 队列先堵死，然后有人给 E2E 加上 `continue-on-error`。允许失败的检查等于没有检查，还额外消耗了信任。

### 3. 并行化：优化关键路径

把 8 个步骤拆成 8 个 job，不一定更快。决定时长的是关键路径。

![流水线阶段与关键路径：build 与测试并行、deploy 等所有校验通过，PR 快车道与 main 发布车道分开](./images/06-pipeline-dag.svg)

> 图注：build 和 test 是并行的。build 不必等测试，deploy 必须等所有校验。这里最常写错：写成 `build: needs: [lint, test]`，关键路径立刻多出几分钟。build 失败和测试失败，本来就该同时暴露。

三条规则：

- 长任务先启动。build 通常是长杆，让它和 lint、单测同时起跑
- 按失败概率排序。lint 几十秒就能红，放最前面。E2E 最慢也最不稳，放最后
- 矩阵任务设 `fail-fast: false`。跨版本矩阵要的是全部失败信息，不是第一条失败就取消其他

### 4. 失败快停，但要分清快停和少跑

两种失败语义要分开。

同一阶段内，确定失败就终止后续昂贵步骤。lint 挂了，不用再跑 E2E。

同一阶段的并行分支，不要互相取消。矩阵和多包测试被取消后，你只能一个个修，修一个跑一次。

还有一条容易被忽略：流水线要定期跑一次冷缓存。缓存是隐藏依赖。只在有缓存时才通过的构建，等于把可复现性抵押给了缓存。每周清一次缓存跑全量，是给产线做体检。

### 5. 时间预算

没有预算的流水线会自然膨胀。每加一个检查加 30 秒，一年后 PR 要等 25 分钟。然后所有人开始“先合并再修”。

| 环节 | 目标 p95 | 依据 |
| --- | --- | --- |
| PR 首次反馈（lint、类型、单测） | < 3 分钟 | 超过 3 分钟，人开始切去别的事，切换成本高于等待 |
| PR 全绿（含构建与预览环境） | < 10 分钟 | 超过 10 分钟，人会同时开三个 PR，评审质量下降 |
| main 合入到产物可部署 | < 15 分钟 | 决定一天能发几次 |
| 部署生效（切指针） | < 1 分钟 | 前端相对后端的结构性优势，别浪费 |
| 回滚到上一版本 | < 5 分钟 | 必须是操作，不是流程 |
| 冷缓存全量构建 | < 20 分钟 | 灾备能力，验证缓存全丢也能交付 |

这些数字是经验区间。先定数字再设计，这个顺序不能反。预算写进仓库的 `docs/pipeline.md`，超了要解释。做法和第五篇的 warning 预算一样。

## 三、GitHub Actions：一份能用的骨架

### 1. 触发、并发与权限

```yaml
# .github/workflows/ci.yml
name: ci

on:
  pull_request:
  push:
    branches: [main]

# 同一个 PR 的新提交，取消上一次还在跑的流水线
concurrency:
  group: ci-${{ github.workflow }}-${{ github.ref }}
  cancel-in-progress: ${{ github.event_name == 'pull_request' }}

# 默认最小权限，需要什么在 job 级别单独开
permissions:
  contents: read

env:
  NODE_VERSION: '26'
  TURBO_TELEMETRY_DISABLED: '1'
```

`concurrency` 是性价比最高的一行配置。没有它，一个 PR 推三次，就有三条流水线抢 runner。最旧那条还在计费，结果却没人看。

`permissions` 默认给 `read`，是供应链安全的基本姿势。很多事故的起点，是 `permissions: write-all` 加一个被投毒的第三方 action。

### 2. job 图：并行校验，串行部署

```yaml
jobs:
  lint:
    runs-on: ubuntu-24.04
    steps:
      - uses: actions/checkout@v7
      - uses: pnpm/action-setup@v6
      - uses: actions/setup-node@v7
        with:
          node-version: ${{ env.NODE_VERSION }}
          cache: pnpm            # 托管 pnpm store 缓存，key 自动带 lockfile hash
      - run: pnpm install --frozen-lockfile
      - run: pnpm lint
      - run: pnpm typecheck

  test:
    runs-on: ubuntu-24.04
    steps:
      - uses: actions/checkout@v7
      - uses: pnpm/action-setup@v6
      - uses: actions/setup-node@v7
        with:
          node-version: ${{ env.NODE_VERSION }}
          cache: pnpm
      - run: pnpm install --frozen-lockfile
      - run: pnpm test -- --coverage
      - uses: actions/upload-artifact@v7
        if: always()
        with:
          name: coverage-${{ github.sha }}
          path: coverage/
          retention-days: 7

  build:
    runs-on: ubuntu-24.04
    steps:
      - uses: actions/checkout@v7
        with:
          fetch-depth: 0        # monorepo 的 affected 需要 git 历史做基线
      - uses: pnpm/action-setup@v6
      - uses: actions/setup-node@v7
        with:
          node-version: ${{ env.NODE_VERSION }}
          cache: pnpm
      - run: pnpm install --frozen-lockfile
      - run: pnpm build
        env:
          TURBO_TOKEN: ${{ secrets.TURBO_TOKEN }}
          TURBO_TEAM: ${{ vars.TURBO_TEAM }}
      - name: package
        run: node scripts/pack-artifact.mjs      # 生成 tar.gz + manifest.json
      - uses: actions/upload-artifact@v7
        with:
          name: web-${{ github.sha }}
          path: .artifacts/
          retention-days: 14
          if-no-files-found: error

  deploy:
    if: github.event_name == 'push' && github.ref == 'refs/heads/main'
    needs: [lint, test, build]
    runs-on: ubuntu-24.04
    environment: production        # 环境级 secret、审批与部署记录都挂在这里
    concurrency:
      group: deploy-production     # 生产部署串行，永远不并发
      cancel-in-progress: false
    steps:
      - uses: actions/download-artifact@v8
        with:
          name: web-${{ github.sha }}
          path: .artifacts
      - run: ./scripts/deploy.sh .artifacts
```

四个细节值得单独说。

build 没有 `needs`，所以它和 lint、test 同时起跑。deploy 才 needs 全部。这是第二节那张图的落地。

每个 job 各自 `pnpm install`，看起来重复。从 store 缓存恢复只要 10～20 秒。为了省这 20 秒去传 `node_modules`，会带来几百 MB 的上传下载，还有跨 job 的路径错位。

`upload-artifact` v4 起产物不可变，同名不能覆盖。artifact 名字必须带 `${{ github.sha }}`。否则重跑流水线会直接失败，这个坑几乎每个团队都踩过。

`environment: production` 不只是标签。它承载环境保护规则、环境级 secret 和部署审计记录。

### 3. 缓存：三层，收益差一个数量级

![三层缓存：包缓存、任务缓存、构建器缓存，命中率与收益递减，恢复时间决定净收益](./images/06-cache-layers.svg)

> 图注：第二层最值钱。包缓存省 1～2 分钟，任务缓存命中时省 3～10 分钟。它跳过的是整个任务的执行，不只是下载。第三层在 CI 上收益最不稳定，很多团队配了但命中率不到两成。

| 层 | 缓存什么 | 典型 key | 恢复耗时 | 命中收益 | 失效风险 |
| --- | --- | --- | --- | --- | --- |
| L1 包缓存 | pnpm store、npm cache | lockfile hash | 10～20 s | 省 1～2 min | 低，锁文件变了就该失效 |
| L2 任务缓存 | turbo、nx 任务输出 | 任务输入的 hash（源码、依赖、环境变量） | 5～15 s | 省 3～10 min | 中，漏了 input 会拿到错误产物 |
| L3 构建器缓存 | vite、webpack 文件系统缓存 | 配置 hash | 10～30 s | 不稳定，常低于 20% | 中，跨机器常失效 |

缓存的价值看净收益，不看命中率。

```text
净收益 = 命中时省下的时间 × 命中率 − 恢复耗时 × 次数 − 维护与排障成本
```

一条 30 秒恢复、只省 40 秒的缓存，命中率再高也是负收益。先测 L1 和 L2，L3 默认不开。

L2 有个正确性问题。第四篇讲过，这里再钉一次。远程缓存的 key 是任务输入的 hash。漏一个 input，就会把 A 环境的产物喂给 B 环境。最少要覆盖源码、锁文件、构建脚本、环境变量白名单和 Node 大版本。turbo 2.x 支持给缓存产物签名（`TURBO_REMOTE_CACHE_SIGNATURE_KEY`）。团队共用远程缓存时建议开。它防的是配置错了长期没人发现。

### 4. 矩阵：只在需要的地方展开

```yaml
  test-matrix:
    if: github.event_name == 'push'      # 矩阵只在 main 上跑，PR 不跑
    strategy:
      fail-fast: false
      matrix:
        node: ['24', '26']
        os: [ubuntu-24.04, macos-15]
    runs-on: ${{ matrix.os }}
```

矩阵的成本是乘法。2 个 Node 版本乘 2 个系统，就是 4 份算力、4 份缓存、4 份等待。所以：

- lint 不做矩阵。它和运行时无关，跑一遍就够
- 矩阵覆盖你承诺支持的组合，不覆盖所有组合。承诺 Node 24 和 26，就测这两个
- PR 上只跑主路径，矩阵放到 main 或 nightly。PR 要的是快，不是全

### 5. GitLab CI 的等价物

概念一一对应，写法不同。

```yaml
# .gitlab-ci.yml
stages: [verify, build, deploy]

default:
  image: node:26
  cache:
    key:
      files: [pnpm-lock.yaml]      # 锁文件变了自动换 key
    paths: [.pnpm-store]
  before_script:
    - npm i -g pnpm@12
    - pnpm config set store-dir .pnpm-store
    - pnpm install --frozen-lockfile

lint:
  stage: verify
  script: [pnpm lint, pnpm typecheck]
  interruptible: true              # 新 pipeline 来了可以被打断

unit:
  stage: verify
  script: pnpm test -- --coverage
  artifacts:
    when: always
    expire_in: 1 week
    paths: [coverage/]

build:
  stage: build
  needs: []                        # 空数组表示不等前面的 stage，直接起跑
  script: pnpm build
  artifacts:
    paths: [apps/web/dist]
    expire_in: 1 week

deploy:prod:
  stage: deploy
  needs: [build]
  resource_group: production       # 同一资源组内串行，等价于 Actions 的 concurrency
  rules:
    - if: $CI_COMMIT_BRANCH == "main"
  script: ./scripts/deploy.sh apps/web/dist
```

三个容易混的点。

`cache` 和 `artifacts` 不是一回事。cache 是尽力而为的加速手段，可能因为 runner 不同而拿不到。artifacts 是契约，下游 job 一定拿得到，也有明确的过期时间。把构建产物放 cache 是典型错误。某次 cache 没推上去，部署就拿到了空目录。

`needs: []` 是 GitLab 的 DAG 开关。不写就退回按 stage 串行，关键路径立刻变长。

`interruptible: true` 要配合自动取消设置。只标个记号不起作用。

## 四、构建产物：让“能跑”变成“可交付”

### 1. 产物三件套

合格的产物有三部分：文件、清单、摘要。

```text
web-9f3c2ab/
├── assets/                     # 内容寻址的静态资源
│   ├── index-7c1d2e3f.js
│   ├── OrderDetail-a1b2c3d4.js
│   └── index-5e6f7a8b.css
├── index.html                  # 唯一不带 hash 的入口
└── manifest.json               # 产物身份证
```

```json
{
  "app": "web",
  "commit": "9f3c2ab",
  "builtAt": "2026-12-13T09:12:44Z",
  "node": "26.15.0",
  "pnpm": "12.29.0",
  "lockfileHash": "sha256:4b1f...",
  "digest": "sha256:9d2c...",
  "fileCount": 214
}
```

manifest.json 是发布体系的锚点。没有它，“线上这个版本对应哪个 commit”只能靠猜。有了它，告警里带上 digest，就能反查到源码、依赖和构建环境。排障时间大半浪费在“不知道线上跑的是哪份代码”上。

### 2. 内容寻址

```ts
// vite.config.ts
export default defineConfig({
  build: {
    sourcemap: 'hidden',        // 生成 .map，但不在 JS 末尾留注释
    manifest: true,             // 生成清单，供注入层与预加载使用
    rollupOptions: {
      output: {
        entryFileNames: 'assets/[name]-[hash].js',
        chunkFileNames: 'assets/[name]-[hash].js',
        assetFileNames: 'assets/[name]-[hash][extname]',
      },
    },
  },
});
```

配合两条缓存头，就有了前端独有的原子发布能力。

| 文件 | Cache-Control | 理由 |
| --- | --- | --- |
| `assets/*-[hash].*` | `public, max-age=31536000, immutable` | 内容变则文件名变，可以永久缓存 |
| `index.html` | `no-cache`（配 ETag） | 它是指针，必须每次校验 |
| `config.js`（运行时配置） | `no-cache` 或 `max-age=60` | 见第五节 |

于是发布变成两步：上传新 assets，替换 index.html。assets 是纯新增，幂等。index.html 是一次原子写。旧 assets 不用删，已经打开页面的用户还在引用它们。

清理脚本要按版本年龄删，不能按“是否本次产物”删。这正是开篇事故的直接原因。

### 3. sourcemap：要上传，不要公开

`sourcemap: 'hidden'` 生成 `.map` 文件，但不写 `//# sourceMappingURL=` 注释。浏览器不会自动去拉，错误监控平台能拿到完整堆栈。

三条纪律：

- map 不进 CDN 公开目录。上传到 Sentry 或自建符号服务，用 `release = commit sha` 关联
- CI 里用 `if: always()` 上传。构建失败的那次也可能要排障
- 不要把 map 塞进产物 tar 包，再传到对象存储。那等于公开源码。要归档就走私有制品库

### 4. 可追溯与保留策略

```text
保留规则（示例）
├── 最近 20 个生产版本        永久（回滚窗口）
├── 最近 30 天所有产物        30 天（排障窗口）
├── PR 预览产物               7 天（对应 PR 生命周期）
└── 每次发布的 manifest       永久（审计）
```

“永久保留上一个生产版本”要写死。回滚窗口只有一个要求：在故障最慌的十分钟里，点一下就能用。

## 五、环境与配置：前端最容易翻车的地方

### 1. 构建期注入的陷阱

```ts
// 这段代码把环境焊死进了产物
const apiBase = import.meta.env.VITE_API_BASE;
```

`import.meta.env` 在构建时被替换成字符串字面量。后果有三个。

三个环境构建三次，产物三份。测试过的那份，不一定是上生产的那份。改一个域名要重走流水线，10 分钟起。

这和“一次构建，多次部署”直接冲突。配置在构建期注入，build once 就是一句空话。

### 2. 三种注入方式

```mermaid
flowchart TD
    A["配置需要注入"] --> B{"配置会随环境变吗"}
    B -- "不会（与代码同生命周期）" --> C["构建期注入<br/>import.meta.env<br/>如：sentry release、build number"]
    B -- "会（域名、开关、第三方 key）" --> D{"有服务端渲染吗"}
    D -- "有（Next/Nuxt/SSR）" --> E["服务端注入<br/>请求时读环境变量，注入 HTML"]
    D -- "没有（纯静态托管）" --> F["运行时注入<br/>独立 config.js / window.__CONFIG__"]
    F --> G["config.js 短缓存<br/>HTML 引用带版本参数"]
```

| 方式 | 一次构建多环境 | 改配置要重新构建吗 | 首屏额外请求 | 适用 |
| --- | --- | --- | --- | --- |
| 构建期 `import.meta.env` | 否，一环境一产物 | 要 | 无 | 与代码同生命周期的常量 |
| 运行时 `config.js` | 是 | 不要，改文件即可 | 1 个，可 304 | 纯静态 SPA、CDN 托管 |
| 服务端注入 | 是 | 不要，改环境变量即可 | 无 | SSR、BFF、边缘函数 |

运行时注入的最小实现：

```html
<!-- index.html：只留占位，部署时由脚本或边缘函数替换 -->
<script src="/config.js?v=__BUILD_ID__"></script>
```

```js
// 部署脚本按环境生成，随 index.html 一起上传
window.__APP_CONFIG__ = {
  apiBase: 'https://api.example.com',
  sentryDsn: 'https://xxx@sentry.example.com/1',
  flags: { newCheckout: false },
};
```

```ts
// 业务代码统一从一处读，别散落 window 访问
export const config = window.__APP_CONFIG__ ?? {};
```

权衡要说清楚。运行时配置会多一次请求。这个请求通常返回 304，和 HTML 并行发起。实测对 LCP 的影响在噪声范围内。用一次可缓存的请求，换掉三个环境三份产物，这笔交易通常划算。

### 3. 前端没有秘密

`config.js` 能放域名、开关和公开的第三方 key。地图 JS API key 靠域名白名单限制，可以放。真正的密钥不能放。它在浏览器里，等于公开。

需要凭证的操作走服务端。CI 需要云凭证时，用 OIDC 换短期令牌，不要往仓库里塞长期 AK。

```yaml
permissions:
  id-token: write        # 只给需要换取云凭证的那个 job
  contents: read

steps:
  - uses: aws-actions/configure-aws-credentials@v5
    with:
      role-to-assume: arn:aws:iam::123456789012:role/ci-deploy
      aws-region: ap-east-1
```

OIDC 的好处是没有长期密钥可泄露。令牌有效期以分钟计，绑定到具体仓库、分支和环境。

## 六、部署：把“发布”和“上线”拆开

### 1. 静态发布的四个步骤

![一次构建多次部署：产物以 digest 标识，各环境只切换指针，回滚是把指针切回去而不是重新构建](./images/06-artifact-flow.svg)

> 图注：中间那个 digest 是关键。所有环境引用同一个不可变产物，环境之间只差一份配置和一个指针。右边三条回滚箭头之所以能画成瞬间，是因为没有一步需要重新构建。

```bash
# 1. 上传内容寻址的资源（幂等，可并行，失败重试无副作用）
aws s3 sync .artifacts/assets s3://cdn-bucket/assets \
  --cache-control "public,max-age=31536000,immutable"

# 2. 上传带版本号的入口（不覆盖线上）
aws s3 cp .artifacts/index.html s3://cdn-bucket/releases/$VERSION/index.html

# 3. 切换指针：让 /index.html 指向新版本（一次原子写）
aws s3 cp s3://cdn-bucket/releases/$VERSION/index.html s3://cdn-bucket/index.html \
  --cache-control "no-cache" --metadata-directive REPLACE

# 4. 清理：只删超过 N 天的版本，绝不删“非本次产物”
./scripts/prune-releases.sh --keep-days 30 --keep-last 20
```

第 3 步是唯一的生效点。它之前任何一步失败，线上毫无变化。它之后出问题，把指针切回去。发布系统的复杂度，应该集中在这一步的可控性上。

### 2. 灰度：单位是会话

后端灰度可以按请求分流，前端不行。原因很硬。页面加载后，后续 `import()` 要去拉 chunk。同一会话里一半请求打到 A，一半打到 B，用户会拿 A 的 HTML 去加载 B 的 chunk，直接白屏。

所以前端灰度要满足四条：

- 分流键用用户或会话（cookie、用户 ID hash）。同一会话始终命中同一版本
- 分流点放在边缘（Workers、CDN 规则引擎），不放应用里
- 阶梯推进：5% → 25% → 50% → 100%。每档观察 10～30 分钟，看错误率、白屏率和核心转化
- 两套版本并存期间，assets 必须都在。内容寻址让这条自动成立

![灰度阶梯与回滚：5%、25%、50%、100% 四档推进，异常时整档切回，分桶规则全程不变](./images/06-deploy-strategies.svg)

> 图注：每一档都是整档生效、整档回退。分桶规则在整个灰度期间不能改。改了以后，同一个用户会在两档之间跳，等于人为制造会话内版本不一致。

```js
// 边缘函数里的一次分流（伪代码）
const bucket = hashToBucket(request.cookies.get('uid') ?? ip, 100);
const version = bucket < rolloutPercent ? 'v2' : 'v1';
return fetch(`${origin}/releases/${version}${url.pathname}`);
```

### 3. 三种策略怎么选

| 策略 | 资源成本 | 生效速度 | 回滚速度 | 前端适用性 |
| --- | --- | --- | --- | --- |
| 蓝绿 | 双份环境 | 切 DNS 或指针，秒级 | 秒级 | 静态站点最合适，两套目录加一个指针就是蓝绿 |
| 灰度（按用户） | 单套多版本 | 阶梯，分钟到小时 | 秒级，切回全量旧版 | 推荐，尤其有真实流量可观测时 |
| 滚动 | 无额外 | 逐实例，分钟级 | 慢 | 主要用于 SSR 容器，静态资源用不上 |
| Feature Flag | 无 | 秒级 | 秒级 | 与以上正交，见下节 |

选择顺序：静态资源用内容寻址加指针切换，本身就实现了蓝绿。有流量有监控，再加一层按用户灰度。SSR 容器才需要考虑滚动。

### 4. Feature Flag

部署是技术动作，上线是业务动作。两者绑在一起，任何一次发布都是全量上线，风险没法切分。

| 场景 | 手段 | 生效时间 |
| --- | --- | --- |
| 新功能逐步放量 | 发布开关，按用户、租户、地域 | 秒级 |
| 出问题紧急止血 | kill switch，全量关闭 | 秒级 |
| 长期存在的差异 | 实验开关，带分流比例 | 秒级 |
| 权限、套餐差异 | 权限开关，长期保留 | 秒级 |

Flag 的纪律比工具重要。

- 每个 flag 有 owner 和过期日，写在配置里。没有过期日的 flag，半年后变成没人敢删的 if
- flag 在运行时评估。构建期决定，又会回到一环境一构建
- kill switch 独立于业务逻辑。不能依赖某个接口返回，否则接口挂了连关都关不掉

### 5. 回滚：四种粒度

```mermaid
flowchart TD
    A["线上异常"] --> B{"是功能逻辑问题吗"}
    B -- "是，且已有开关" --> C["L1 关 Flag<br/>秒级，无需发布"]
    B -- "否" --> D{"产物本身有问题吗<br/>（白屏、资源 404）"}
    D -- "是" --> E["L2 切 index 指针<br/>回到上一版本，秒到分钟"]
    D -- "否，是配置或基础设施" --> F["L3 回滚配置或 CDN 版本<br/>分钟级"]
    E --> G{"上一版本还在吗"}
    G -- "在（保留策略生效）" --> H["完成，5 分钟内"]
    G -- "不在" --> I["L4 重新构建旧 commit<br/>10 分钟以上，下策"]
```

| 层级 | 手段 | 生效时间 | 前提 |
| --- | --- | --- | --- |
| L1 | 关 Feature Flag | 秒级 | 功能有开关，且开关不依赖故障组件 |
| L2 | 切 index 指针到上一版本 | 秒到分钟 | 旧产物还在，保留策略生效 |
| L3 | 回滚配置或 CDN 版本 | 分钟级 | 配置与产物分离 |
| L4 | 重新构建旧 commit | 10 分钟以上 | 仅当产物丢失，属于事故处置失败 |

两个坑。

Service Worker 会拖慢回滚。它缓存了旧 HTML。切指针后，部分用户仍拿到旧版本，甚至新旧混用。要么设计好版本协商和 `skipWaiting`，要么在预案里加一步“下发 kill 版本的 SW”。

回滚演练要真做。每季度挑一个非高峰，随机选一个历史版本执行一次 L2 回滚，记录耗时。没演练过的预案等于没有。开篇那次事故就是证据。

## 七、流水线自身的工程化

### 1. 复用

三个以上项目用同一套流水线，复制粘贴会立刻失控。第五篇的“配置即内部包”是同一个道理。

- GitHub：`workflow_call` 做可复用工作流，composite action 封装“安装、缓存、构建”
- GitLab：`include:component` 引用组件，或 `include:local` 共享模板
- 版本锁定：第三方 action 固定到 40 位 commit SHA，不用 `@main`。tag 可以移动，SHA 不能

### 2. 安全：三条底线

- 最小权限。`permissions` 默认只读，按 job 开。`id-token: write` 只给需要 OIDC 的 job
- `pull_request_target` 是雷区。它以目标仓库权限运行，能读 secret。如果 checkout 了 PR 代码再执行，等于把仓库交给陌生人
- fork PR 拿不到 secret 是特性。需要密钥的检查走“维护者批准后运行”，不要想办法绕过

### 3. 度量

| 指标 | 健康值 | 说明 |
| --- | --- | --- |
| PR 流水线 p95 时长 | < 10 min | 最直接影响开发者体验的数 |
| 流水线失败率（非代码原因） | < 5% | 高于 5% 说明基础设施不稳，团队会开始无视红灯 |
| flaky 用例占比 | < 2% | 超过就优先修测试，不要加重试 |
| 缓存命中率（L1、L2） | > 70% | 低于 50% 的缓存要重设 key，不是加大容量 |
| 部署频率 | 按团队定 | DORA 指标之一，反映流水线有没有被用起来 |
| 变更失败率 | < 15% | 发布后需要回滚或热修的比例 |
| 恢复时长 | < 30 min | DORA 2024 起把 MTTR 改称 failed deployment recovery time，定义更聚焦“从失败部署到恢复服务” |

最后一行多说一句。恢复时长要从发现算起，不能从开始修算起。前者包含发现延迟，而发现延迟由监控和发布验证决定。所以部署后必须有自动冒烟，不能等人反馈。

### 4. 成本与体验

- 并发与排队。自托管 runner 的队列等待经常比执行时间还长。先看排队，再谈优化
- artifact 保留期。默认 90 天会让存储账单悄悄膨胀。按用途设 7、14、30 天
- 本地可复现。把关键步骤收敛成 `pnpm ci:verify`。不要指望 `act` 完全模拟 Actions。它的价值在步骤可复现，不在环境可复现

## 八、反模式清单

| 反模式 | 症状 | 后果 |
| --- | --- | --- |
| 一环境一构建 | 每个环境一份产物，构建三次 | 测过的不是发的，“一次构建”失效 |
| build 等 test 再跑 | `needs: [lint, test]` 串在 build 前 | 关键路径白白多几分钟 |
| PR 跑全量 E2E | PR 要等 20 分钟 | 队列堵死，然后被 `continue-on-error` 阉割 |
| 产物原地覆盖 | 每次发布删旧文件、同名覆盖 | 已打开页面的用户白屏，回滚无从下手 |
| 用 cache 传产物 | 部署偶发拿到空目录 | cache 是尽力而为，不是契约 |
| sourcemap 公开 | `.map` 和 JS 一起上 CDN | 源码泄露，还会被爬虫批量抓取 |
| 配置构建期注入 | 改域名要重新发版 | 发布频率被配置变更绑架 |
| 灰度按请求分流 | 部分用户白屏、chunk 404 | 会话内版本不一致 |
| 回滚靠重新构建 | 回滚要 15 分钟 | 故障窗口被拉长一个数量级 |
| 没有回滚演练 | 预案写在文档里 | 真出事时发现缺权限、缺产物、缺步骤 |
| 第三方 action 用 `@main` | 上游一改，流水线行为变了 | 供应链攻击面，且不可复现 |

倒数第二条最值得记。发布系统的质量，体现在出事那 1 次的 5 分钟里。顺利的时候，所有方案看起来都一样，只有回滚路径会把设计差异暴露出来。

## 九、总结：从明天开始的三步

- 第一步，半天：PR 流水线只留 lint、类型、单测和构建，把时长压到 10 分钟内。同时把 `permissions` 收到只读
- 第二步，一天：产物打包成 tar.gz 加 manifest，进制品库。部署改成“上传 assets 加切指针”。回滚从此不用重新构建
- 第三步，一周：配置从构建期搬到运行时。加一层按用户灰度，配一个 kill switch。挑一个历史版本演练一次回滚，记录耗时

验收看四个数：PR p95 小于 10 分钟，回滚小于 5 分钟，变更失败率低于 15%，缓存命中率高于 70%。

还有一句判断标准。CI 的产出是可信的判定，CD 的产出是可回滚的变更。把这两件事分开，很多设计选择就没有争议了。产物不可变，因为要能取回。配置在运行时注入，因为要复用同一份产物。回滚要演练，因为可信度只能验证，不能声明。

流水线把代码送到了线上，但“线上好不好”还没有答案。发布后的错误率、白屏率、核心指标有没有掉，靠什么在 5 分钟内发现，是下一篇《前端测试体系全景》的起点。那一篇把测试从合并前的门禁，扩展成覆盖发布前后的质量网络。

> 核验来源（访问日期：2026-12-13）：[GitHub Actions 文档](https://docs.github.com/actions)、[actions/checkout](https://github.com/actions/checkout)、[actions/setup-node](https://github.com/actions/setup-node)、[actions/upload-artifact](https://github.com/actions/upload-artifact)、[actions/cache](https://github.com/actions/cache)、[GitLab CI/CD 文档](https://docs.gitlab.com/ee/ci/)、[GitLab CI/CD Components](https://docs.gitlab.com/ee/ci/components/)、[Turborepo Remote Caching](https://turborepo.com/docs/core-concepts/remote-caching)、[Vite Build Options](https://vite.dev/config/build-options)、[MDN HTTP 缓存](https://developer.mozilla.org/zh-CN/docs/Web/HTTP/Caching)、[GitHub OIDC 文档](https://docs.github.com/actions/deployment/security-hardening-your-deployments/about-security-hardening-with-openid-connect)、[DORA 2024 报告](https://dora.dev/research/2024/dora-report/)。文中版本基线：actions/checkout 7.0.1、actions/setup-node 7.2.0、actions/upload-artifact 7.0.2、actions/download-artifact 8.0.2、actions/cache 6.1.0、pnpm/action-setup 6.1.1（查询自 GitHub Releases）；pnpm 12.29.0、turbo 2.11.14、vite 8.4.2（查询自 npm registry）；Node.js 26 为当前 LTS（代号 Lithium），24 处于维护期。文中时长、命中率、预算为经验区间，请按团队规模和流量校准。
