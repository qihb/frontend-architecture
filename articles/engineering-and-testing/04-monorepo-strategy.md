# 第四篇：Monorepo 策略——pnpm workspace 与 Turborepo 实战

**核心要点：**

- monorepo 真正卖的不是"少开几个仓库"，而是**原子变更**和**一张机器可读的依赖图**；它的成本却摊在每个人头上（安装、CI、权限）。**收益局部、成本全局**，这是它组织上失败的根本原因，也是所有工具优化的靶心
- 单仓 vs 多仓不是规模问题，是三个问题：跨包变更是否需要原子性、边界能否被机器检查、团队是否共享发布节奏。**规模不是判据，耦合度才是**
- pnpm 的价值不在快，在**确定性**：严格 `node_modules` 让"没声明就 import 不到"，workspace 协议让本地包像发布包一样被消费，catalog 把版本收敛到一行
- 任务编排的本质是"包图 × 任务图"。Turborepo 只做这两张图，所以半天能学会；Nx 把项目图、任务推断、生成器、release 都做进去了，所以能干更多、也更需要有人养
- 缓存的第一原则是**正确性**，不是命中率。`inputs` 少写一个环境变量，你会得到"很快的错误结果"
- affected 的准确性完全取决于依赖图的准确性，而依赖图来自 `package.json` 的声明。所以**边界执法是 affected 的前置条件**，不是代码洁癖
- 发布用 changesets 管"版本意图"，用 workspace 协议管"本地引用"，两者分工明确；`fixed` 组是收敛"版本风暴"的唯一实用手段

**这篇适合谁看：**

- 正在评估"要不要合仓"，或者已经合了、但天天被安装时间和 CI 排队折磨的同学
- 仓库里已经有一堆 `packages/`，但谁都 import 谁、改一个包就得全量构建的同学
- 要设计一套"多人多包"协作规范的架构或基建负责人

## 一、开篇：一次改动，四个仓库

一个很普通的需求：给订单列表加一个"批量导出"按钮。

听起来是一个前端需求。实际发生的事是：

1. `acme-ui` 仓库加一个 `ExportButton` 组件，发版 `1.8.0`
2. `acme-api-client` 仓库加一个 `exportOrders()` 方法，发版 `2.3.0`
3. `acme-web` 升级两个依赖，改代码，提 PR
4. `acme-admin` 也想用这个按钮，再升一次依赖
5. 测试环境挂了——`acme-admin` 还停在 `acme-ui@1.6`，而 `acme-ui@1.8` 顺手改了某个 CSS 变量的默认值

五个动作，四次发版，两次人肉对齐版本，一次跨仓库联调。而这个需求本身，可能只有 80 行代码。

这就是多仓的日常。它并不"落后"——每个仓库有独立的 owner、独立的发布节奏、独立的权限，边界清楚得很。代价是：**跨边界的变更没有原子性**。你无法在一个 PR 里同时改"组件 + 调用方 + 测试"，也无法原子回滚。

monorepo 解决的就是这件事：把一次跨仓库的"分布式事务"，压缩成一次提交。

但它同时制造了一个新问题：**边界没了**。

在多仓里，你物理上 import 不到一个没装的包。在单仓里，`import '../../apps/admin/src/secret'` 是能跑的——路径就在那儿。于是，原本由仓库物理隔离免费提供的约束，全部消失了。**约束不会消失，只会转移**：要么转移到工具上，要么转移到人的自觉上。而人的自觉，在 deadline 面前一文不值。

所以这篇文章真正想说的是三句话：

1. **monorepo 不是取消边界，是把边界从"物理隔离"换成"逻辑约束 + 机器执法"**
2. 换成功了，你得到原子变更和一张可计算的依赖图；换失败了，你得到一个比多仓腐化得更快的大泥球
3. pnpm 和 Turborepo 只是两台执法机器。**先想清楚边界，再选机器**

## 二、先算账：收益是局部的，成本是全局的

### 1. 四张收益牌

| 收益 | 具体表现 | 谁受益 | 多仓下能怎么近似 |
| --- | --- | --- | --- |
| 原子变更 | 一个 PR 改完 app + 依赖包，CI 一起验证，一起回滚 | 做跨包需求的人 | 基本无解，只能靠"发版顺序 + 联调" |
| 单一版本 | React、TypeScript、ESLint 全仓一个版本，升级一次 | 基建 / 平台 | 逐仓升级，永远升不完 |
| 依赖图可见 | affected 构建、影响面分析、"改这个包会炸谁" | 所有人 | 靠人脑、`grep` 和口口相传 |
| 统一工具链 | 一套 lint / test / build 配置，新人一次学会 | 新人、评审人 | 每仓一套，风格靠缘分 |

这四张牌里，只有第一张是"多仓无法替代"的。另外三张，多仓也能做，只是要额外投入——而且通常没人投。

### 2. 三张成本牌

**第一张，安装与构建放大。** N 个包就有 N 份依赖视图。pnpm 用硬链接把磁盘占用压下去了，但压不下去的是**解析成本**和**进程启动成本**：`pnpm install` 仍要解析整张图，CI 仍要起 N 个 Node 进程。

**第二张，CI 排队与权限。** 一个仓库一条流水线，所有人共享。一个坏 commit 能让全公司等；`CODEOWNERS` 从"可选"变成"必需品"；谁有权合并 `packages/ui`，成了一个需要开会决定的问题。

**第三张，边界腐化。** 这张最深，也最容易被低估。多仓时，"能不能依赖"是文件系统决定的；单仓时，"能不能依赖"是**没人管**的。半年后你打开仓库，会发现 `packages/utils` 里 import 了 `apps/web` 的 store，而所有人都觉得"反正能跑"。

### 3. 关键不等式：收益局部，成本全局

这是 monorepo 最容易被忽略的一层，也是它经常"技术上正确、组织上失败"的原因。

- **收益归"做跨包变更的人"**：可能 20% 的人、20% 的时间
- **成本归"所有人、所有时间"**：每次 install、每个 PR、每次 CI 排队

粗算一笔账（50 人团队，按经验值）：

| 成本项 | 单次 | 频次 | 折算 |
| --- | --- | --- | --- |
| 安装变慢 | +20 秒 | 每人每天 3 次 | ≈ 4 人时/天 |
| 全量 CI | 30 分钟（vs affected 5 分钟） | 每天 20 个 PR | ≈ 8 人时/天 |
| 版本对齐沟通 | 每次跨包需求 0.5 小时 | 每周 3 次 | ≈ 1.5 人时/天 |

按 250 个工作日算，一年接近 3400 人时，约等于 1.7 个全职工程师。注意，这笔钱**不会出现在任何一张预算表上**，它均匀地摊进了每个人的一天里。

所以结论不是"别做 monorepo"，而是：**没有缓存的 monorepo，是在向全公司收税。** 工具的全部意义，就是把上表的分母压到接近 0，让"收益局部、成本全局"这个不等式翻转过来。

![monorepo 的收益与成本：收益归做跨包变更的人，成本摊给所有人所有时间](./images/04-benefit-cost.svg)

> 图注：左右两栏的面积一样大，这才是问题所在。收益只落在少数人、少数时间上，成本却均匀地落在每个人、每一天里。所有工具优化的靶心，都是右侧那一栏。

### 4. 决策表：什么情况下该合

| 信号 | 倾向单仓 | 倾向多仓 |
| --- | --- | --- |
| 跨包变更频率 | 每周都有 | 一季度一次 |
| 包之间的关系 | 共享领域模型 / 设计系统 | 产品线之间几乎不共享 |
| 是否需要原子回滚 | 前后端 / 多端同版本发布 | 各自独立发布 |
| 团队规模 | < 50 人，一个发布节奏 | > 100 人、多地域、含外包 |
| 权限与合规 | 无特殊要求 | 需要物理隔离 / 审计 |
| 包数量 | 5 – 100 | < 5 或 > 500 |

看这张表要抓一个要点：**规模不是判据，耦合度才是。**

20 个互不依赖的项目塞进一个仓，是给自己找麻烦——你付出了全部成本，一张收益牌都没拿到。3 个高度耦合的项目分成三个仓，是给协作上刑——每次改动都是一次跨仓库接力。

## 三、pnpm：把依赖变成契约

### 1. 先纠正一个误解：pnpm 快，但不是因为快

大家提 pnpm 第一句都是"快"。硬链接 + 内容寻址存储确实快，但在 monorepo 里，它不可替代的地方不是速度，是**`node_modules` 的结构**。

npm / yarn 的扁平化 hoisting 长这样：

```
node_modules/
├── react/
├── lodash/          ← 你的 package.json 里根本没写它
└── dayjs/
```

这叫**幽灵依赖**（phantom dependency）：你能 import 一个没声明的包，只因为别人装了它。单项目里这是隐患，monorepo 里这是灾难——`packages/a` 能 `import 'lodash'`，只因为 `apps/web` 装了它。哪天 `apps/web` 升级或删掉这个依赖，`packages/a` 就崩，而且**在 `packages/a` 自己的目录里永远复现不了**。

pnpm 的结构是：

```
node_modules/
├── .pnpm/
│   ├── react@19.2.0/node_modules/react
│   └── lodash@4.17.21/node_modules/lodash
└── react -> .pnpm/react@19.2.0/node_modules/react
```

每个包的 `node_modules` 里只有**它自己声明过的依赖**（外加少量提升到根的 public hoist）。于是"没声明就 import 不到"成了默认行为。

**这是 monorepo 里最便宜的一条边界执法**：不用写规则、不用跑检查，安装完就生效。

一个诚实的提醒：pnpm 默认仍会 public hoist 一部分包（如 `*eslint*`、`*prettier*`），所以"完全严格"并不成立。要更严格就显式配置 `publicHoistPattern: []`，并接受某些工具（ESLint 插件解析、部分 CLI）需要额外配置。

### 2. workspace 协议：本地包像发布包一样被消费

```json
{
  "name": "@acme/web",
  "dependencies": {
    "@acme/ui": "workspace:^"
  }
}
```

三种写法，发布时的替换结果不同：

| 写法 | 本地行为 | `pnpm publish` 后 |
| --- | --- | --- |
| `workspace:*` | 软链到本地包 | `1.8.0`（精确版本） |
| `workspace:^` | 软链到本地包 | `^1.8.0` |
| `workspace:~` | 软链到本地包 | `~1.8.0` |

为什么必须用它，而不是 `file:../ui`？三个原因：

- `file:` 会复制或软链，绕过了版本语义，`pnpm why` 和依赖图都会失真
- `workspace:` 保留了"这是一个包依赖"的语义，`pnpm publish` / `changeset publish` 会自动替换成真实版本
- Turborepo / Nx 的包图，是靠 workspace 协议和 `package.json` 认亲的

内部包之间**一律用 `workspace:`，不要用 `file:` 或相对路径**。这条规则的收益在半年后才显形：当你想把某个包拆出去独立发布时，改动量是零。

### 3. catalog：版本的单点真相

catalog 是 pnpm 里被严重低估的设施。它把"某个依赖的版本范围"变成一个**具名常量**，全仓引用：

```yaml
# pnpm-workspace.yaml
catalog:
  react: ^19.2.0
  react-dom: ^19.2.0
```

```json
{
  "dependencies": {
    "react": "catalog:",
    "react-dom": "catalog:"
  }
}
```

三个直接收益：升级只改一行；`package.json` 不再因为升级产生 merge 冲突；同一个库不会在仓里出现三个版本。

但 catalog 有三个必须知道的陷阱：

**陷阱一：catalog 统一的是"声明"，不是"运行时单例"。** React 必须是 `peerDependencies`，不能是 `dependencies`。否则 `packages/ui` 和 `apps/web` 各自装一份 React，你会在某个 hooks 调用里收到"Invalid hook call"——而这个 bug 的排查成本，远高于当初省下的那点配置。

**陷阱二：多版本共存是正当需求，不要硬压。** React 17/18 迁移期、两代设计系统并存期，需要具名 catalog：

```yaml
catalogs:
  legacy-react18:
    react: ^18.3.1
    react-dom: ^18.3.1
```

包里写 `"react": "catalog:legacy-react18"`。**具名 catalog 是"有意的多版本"，比偷偷装两个版本好一百倍**——前者可审计，后者只能靠事故发现。

**陷阱三：catalog 会变成第二个 lockfile。** 什么都往里塞，最后 `pnpm-workspace.yaml` 有两百行，任何一次升级都要改它，冲突从 `package.json` 转移到了这里。判断标准：**跨 3 个以上包使用的依赖进 catalog，只有一两个包用的留在原地。**

另外，pnpm 12.2 起 catalog 里可以放 `workspace:` 条目，内部包的版本范围也能单点：

```yaml
catalog:
  "@acme/ui": workspace:^
```

### 4. 一份能直接用的 `pnpm-workspace.yaml`

```yaml
packages:
  - "apps/*"
  - "packages/*"
  - "tools/*"

catalog:
  react: ^19.2.0
  react-dom: ^19.2.0
  typescript: ~5.9.0
  vite: ^7.1.0

catalogs:
  legacy-react18:
    react: ^18.3.1
    react-dom: ^18.3.1

# pnpm 11+：构建脚本白名单（合并了 v10 的 onlyBuiltDependencies 等四个设置）
allowBuilds:
  esbuild: true
  sharp: true
  "@parcel/watcher": true
  core-js: false

# 供应链冷静期：单位是分钟。3 天内新发布的版本不自动选中
minimumReleaseAge: 4320
```

两个版本相关的坑，提前说清：

- **pnpm 11 起，`.npmrc` 只读认证和 registry 配置**，其余设置（`hoist-pattern`、`node-linker`、`shamefully-hoist`……）全部迁到 `pnpm-workspace.yaml`，用 camelCase 键名。迁移用 `pnx codemod run pnpm-v10-to-v11`
- **pnpm 12 对不认识的配置项不再沉默**（`ERR_PNPM_UNRECOGNIZED_WORKSPACE_SETTINGS`：项目 pin 了 pnpm 版本时直接报错，否则先警告），升级时先跑一次 `pnpm install` 把拼写错误清干净

`minimumReleaseAge` 值得单独说一句：它把"依赖供应链投毒"的窗口从"发布即刻"推到"发布 3 天后"。放在 monorepo 根配置里，**一次配置，全仓生效**——这是单仓一个被低估的安全红利。多仓时代，你得在 20 个仓库里各配一遍，然后总有几个漏掉。

### 5. 日常治理的四条命令

| 命令 | 用途 |
| --- | --- |
| `pnpm why react` | 谁把这个包引进来的，完整的引用链 |
| `pnpm list -r --depth -1` | 每个包的**直接**依赖，用来发现"某包偷偷装了 axios" |
| `pnpm -r exec <cmd>` | 在所有包里批量执行（如清理 `dist`） |
| `pnpm dedupe` | 尝试把重复版本收敛到同一份 |

再配合 `overrides` 强制单版本（同样写在 `pnpm-workspace.yaml`，可以直接引用 catalog）：

```yaml
overrides:
  react: "catalog:"
  typescript: "catalog:"
```

overrides 是"最后手段"，不是常规手段。它的正确用法是**临时压住一个已知的版本冲突**，并在注释或 issue 里写清"为什么"和"什么时候能删"。常年堆着二十条 override 的仓库，说明依赖治理已经失控。

## 四、包边界：monorepo 的宪法

### 1. 三层结构，一条方向

```
acme-frontend/
├── apps/                  # 可部署物，是依赖图的叶子
│   ├── web/               # C 端，Next.js
│   ├── admin/             # 运营后台，Vite + React
│   └── docs/              # 文档站
├── packages/              # 可复用库，是内部节点
│   ├── ui/                # 设计系统（发布到私有 registry）
│   ├── api-client/        # OpenAPI 生成的请求层
│   ├── utils/             # 纯函数，零依赖
│   └── config/            # eslint / tsconfig / tailwind 共享配置
└── tools/
    └── scripts/
```

规则一句话：**依赖只能从上往下流。**

- `apps` 可以依赖 `packages`，**`packages` 永远不能依赖 `apps`**
- `apps` 之间**不能互相依赖**（要共享，抽成 package）
- `packages` 内部按"基础 → 组合"分层：`utils` / `config` 在最底，`api-client` 中间，`ui` 偏上

为什么要死守这条线？因为**它是 affected 构建能成立的前提**。`apps` 是叶子，改 `apps/web` 不会影响任何人；一旦 `apps` 之间互相依赖，你的"独立部署"就成了幻觉——改 A 要重新部署 B，而你通常不会记得。

![依赖方向：apps 是叶子，packages 分组合层与基础层，反向依赖与 apps 互依赖都是违规](./images/04-package-graph.svg)

> 图注：蓝色实线是允许的方向，红色虚线是必须被拦下的两类违规。注意 `packages` 内部还有一层：`ui` 可以依赖 `utils`，反过来不行。这条"同层只能依赖更基础的同层"的规则，是防止 `utils` 变成垃圾抽屉的唯一办法。

### 2. 用 `exports` 封住内部路径

```json
{
  "name": "@acme/ui",
  "version": "1.8.0",
  "type": "module",
  "exports": {
    ".": {
      "types": "./dist/index.d.ts",
      "import": "./dist/index.js"
    },
    "./styles.css": "./dist/styles.css"
  },
  "peerDependencies": {
    "react": "^19.0.0",
    "react-dom": "^19.0.0"
  }
}
```

`exports` 字段是包的"公共 API 清单"。没有它，别人可以 `import '@acme/ui/src/button/internal/use-ripple'`——你的内部实现立刻变成公共契约，重构自由归零。

配 `exports` 有个副作用要知道：它同时**禁止了深路径导入**，所以如果你的包历史上被人深引过，升级时会一片红。这是好事，早红比晚红好。

### 3. 三层执法，从便宜到贵

**第一层：pnpm 的严格 `node_modules`。** 零成本，挡住"没声明就 import"。

**第二层：`turbo boundaries`。** Turborepo 2.4 起提供的实验性能力，检查两类违规：

- 导入了包目录**之外**的文件（`../../apps/web/src/store`）
- 导入了 `package.json` 里**没声明**的包

它还能用 tags 表达"谁能依赖谁"：

```jsonc
// packages/ui/turbo.json
{ "tags": ["internal"] }
```

```jsonc
// 根 turbo.json
{
  "boundaries": {
    "tags": {
      "public": {
        "dependencies": { "deny": ["internal"] }
      }
    }
  }
}
```

```bash
turbo boundaries
```

注意它仍是**实验性**的，规则表达力有限，别指望它覆盖全部场景。

**第三层：`dependency-cruiser` 或 `eslint-plugin-boundaries`。** 表达力最强，能写出"`packages/utils` 不得依赖 `packages/ui`"这种精确规则，也能画出依赖图：

```js
// .dependency-cruiser.cjs（节选）
module.exports = {
  forbidden: [
    {
      name: "no-package-to-app",
      severity: "error",
      from: { path: "^packages/" },
      to: { path: "^apps/" },
    },
    {
      name: "no-deep-import",
      severity: "error",
      from: { path: "^apps/" },
      to: { path: "^packages/[^/]+/(src|dist)/" },
    },
    // apps 之间的互依赖，用 eslint-plugin-boundaries 的 element types 更自然：
    // type 为 app 的元素只允许依赖 type 为 package 的元素
  ],
};
```

三层的关系是**成本递增、表达力递增**：第一层免费，第二层几乎免费，第三层要维护规则文件。**先上第一、二层，第三层只写你真正被咬过的规则。**

### 4. 三个必然出现的反模式

| 反模式 | 症状 | 后果 |
| --- | --- | --- |
| `packages/ui` 上帝化 | 所有业务组件都往里塞，包括"订单详情卡片" | 改任何组件都影响所有 app，affected 失效，发布节奏被一个包绑死 |
| `packages/utils` 垃圾抽屉 | 无 owner、无测试、什么都往里放 | 半年后没人敢动，也没人知道里面有什么 |
| 用 monorepo 掩盖组织边界 | 三个团队共享一个 `packages/shared` | 谁都不敢改，最后各自 fork 一份，回到多仓但更糟 |

第三条最值得警惕。**monorepo 不解决组织问题，它只是让组织问题变得可见。** 如果两个团队本来就不该共享代码，合仓只会把"接口协商"变成"代码冲突"。

判断一个包该不该存在，只问一句：**它有明确的 owner 和明确的公共 API 吗？** 两个都没有，它就不该是一个包，应该是一段复制粘贴的代码——复制至少是诚实的。

## 五、任务编排：包图 × 任务图

### 1. 四个概念，一张图

Turborepo 的心智模型极小，只有四个概念：

| 概念 | 含义 |
| --- | --- |
| `tasks` | 一个任务名（就是 `package.json` 里的 script 名） |
| `dependsOn` | 这个任务依赖谁。`^build` 表示"所有上游包的 build" |
| `inputs` | 参与 hash 计算的文件和变量。**决定缓存是否命中** |
| `outputs` | 产物路径。**决定缓存能不能回放** |

`turbo` 干的事，本质是：读 `package.json` 得到**包图**，读 `turbo.json` 得到**任务图**，两图相乘得到"包 × 任务"的节点，按拓扑序执行，每个节点算 hash 查缓存。

### 2. 一份能直接用的 `turbo.json`

```json
{
  "$schema": "https://turborepo.dev/schema.json",
  "globalDependencies": ["tsconfig.base.json", ".npmrc", "pnpm-workspace.yaml"],
  "globalEnv": ["CI", "NODE_ENV"],
  "tasks": {
    "build": {
      "dependsOn": ["^build"],
      "inputs": ["$TURBO_DEFAULT$", ".env*"],
      "outputs": ["dist/**", ".next/**", "!.next/cache/**"]
    },
    "lint": {
      "dependsOn": ["^build"]
    },
    "test": {
      "dependsOn": ["^build"],
      "outputs": ["coverage/**"]
    },
    "typecheck": {
      "dependsOn": ["^build"]
    },
    "dev": {
      "cache": false,
      "persistent": true
    }
  }
}
```

几个容易写错的地方：

- **`tasks` 不是 `pipeline`**。2.0 起改名，网上大量教程还是旧写法，抄了会报 schema 错
- **`^build` 是"上游包的 build"，不是"自己的 build"**。同包内要先 lint 再 build，写 `"dependsOn": ["lint"]`（不带 `^`）
- **`$TURBO_DEFAULT$` 表示"默认输入集合 + 我追加的这些"**，不写它而只写 `.env*`，会把源码排除在 hash 之外——这是最致命的错误
- **`dev` 必须 `cache: false` + `persistent: true`**，否则 turbo 会等一个永不退出的进程

### 3. 缓存正确性：三个最常漏的 input

缓存出问题，99% 不是 turbo 的 bug，是 `inputs` 声明不全。三个高频漏项：

**漏项一：环境变量。** Vite 的 `VITE_*`、Next 的 `NEXT_PUBLIC_*`，改了就改变产物。必须显式声明：

```json
{
  "tasks": {
    "build": {
      "env": ["VITE_API_BASE", "NEXT_PUBLIC_REGION"],
      "passThroughEnv": ["SENTRY_AUTH_TOKEN"]
    }
  }
}
```

`env` 参与 hash；`passThroughEnv` 只是透传给进程、不参与 hash（用于 token 这类"有它才能跑，但它不影响产物内容"的变量）。

**漏项二：根配置。** `tsconfig.base.json` 改一行，全仓产物的类型都可能变。放 `globalDependencies`。

**漏项三：代码生成的上游。** `packages/api-client` 由 OpenAPI schema 生成，那 `openapi.yaml` 必须在 `inputs` 里。否则后端加了字段、你重新生成、turbo 说"输入没变，命中缓存"——然后线上少一个字段。

一句判断法：**"这个文件改了，产物会不会变？会，就必须进 inputs。"**

### 4. 命中率怎么读，低了怎么查

```bash
turbo run build --dry=json | jq '.tasks[] | {taskId, hash, cache}'
turbo run build --summarize
```

命中率低，通常就三个原因：

| 现象 | 原因 | 修法 |
| --- | --- | --- |
| 每次都 miss | `outputs` 没声明，缓存无法回放 | 补 `outputs` |
| 改 README 也重建 | `inputs` 太宽（默认含全目录） | 显式收窄 `inputs` |
| CI 上从不命中 | hash 里混入了不稳定值（commit sha、时间戳） | 检查 `env` 与生成脚本 |

第三个最难查。典型症状：本地命中率 90%，CI 上 0%。原因往往是某个构建脚本把 `GITHUB_SHA` 写进了产物，而它被 `env` 声明进了 hash。

## 六、affected：大型仓库的生命线

### 1. 20 个包时，全量构建就死了

20 个包 × 平均 40 秒 ≈ 13 分钟（串行）。8 核并行能压到 2 分钟，但每天 50 个 PR 就是 100 分钟纯等待，而这 50 个 PR 里 45 个只改了一个包。

更糟的是心理层面的：当 CI 稳定地要 20 分钟，开发者就开始**绕过它**——本地不跑、跳过 hook、合并前不看结果。"慢"不会让人更谨慎，只会让人更敷衍。

![affected 计算链路：git diff → 变更的包 → 反向依赖闭包 → 包 × 任务图 → hash 查缓存](./images/04-affected-pipeline.svg)

> 图注：整条链路里，唯一"不来自工具"的输入是第 3 步——依赖闭包。它读的是 `package.json` 的声明，不是真实的 `import` 语句。图错一步，后面全错，而且错得很安静。

### 2. 四种 affected 写法

```bash
# 1. 自 origin/main 以来变更的包，及其全部上游依赖
turbo run build --filter='...[origin/main]'

# 2. 某个 app 及其依赖
turbo run build --filter='@acme/web...'

# 3. 依赖了 @acme/ui 的所有包（下游）
turbo run build --filter='...@acme/ui'

# 4. 2.10+ 可以把 --affected 与 filter 组合
TURBO_SCM_BASE=origin/main turbo run test --affected --filter='!docs'
```

语法就记一条：**`...` 在前面是"依赖"，在后面是"依赖者"。**

`[origin/main]` 是 git ref 选择器，表示"与这个 ref 相比变更了的包"。所以 CI 里必须 `fetch-depth: 0`——浅克隆拿不到完整历史，affected 要么退化成全量，要么算错。这是 GitHub Actions 上最常见的一个坑：

```yaml
- uses: actions/checkout@v4
  with:
    fetch-depth: 0        # 没有这一行，affected 就是摆设
```

### 3. affected 的准确性 = 依赖图的准确性

这是本节最重要的一句话。

**turbo 不知道你 `import` 了什么，它只知道 `package.json` 里写了什么。**

于是有一个很隐蔽的事故路径：

1. `apps/web` 里写了 `import { formatPrice } from '@acme/utils'`
2. 但 `package.json` 里没声明 `@acme/utils`（因为 pnpm 的 public hoist 或者别的包装了它，本地能跑）
3. 某天 `packages/utils` 改了 `formatPrice`
4. affected 认为"没人依赖 utils"，不构建 `apps/web`
5. 线上价格显示错了

所以第四节讲的边界执法，**不是代码洁癖，是 CI 正确性的一部分**。依赖图错了，缓存和 affected 都会给你"很快的错误结果"——比慢更危险。

### 4. 远程缓存：让新机器第一次构建就命中

```bash
turbo login
turbo link
```

或者在 CI 里用环境变量：

```yaml
env:
  TURBO_TOKEN: ${{ secrets.TURBO_TOKEN }}
  TURBO_TEAM: ${{ vars.TURBO_TEAM }}
```

远程缓存的价值不在"省 CI 时间"，在**跨机器复用**：同事 A 构建过的产物，同事 B 拉下来直接命中；CI 上构建过的，本地直接命中。

判断它是否真的在工作，有个很朴素的办法：**新克隆一个仓库，跑一次 build，看是不是秒过。** 如果它老老实实跑了 3 分钟，那缓存等于没有。

## 七、Turborepo vs Nx：模型之争

### 1. 不是快慢之争

网上对比文章喜欢比构建速度，这个维度参考价值很低——两者都做了文件级 hash + 远程缓存，差距远小于"你有没有正确声明 inputs"。

真正的差别在**模型**：

| 维度 | Turborepo | Nx |
| --- | --- | --- |
| 核心模型 | 包图 + 任务图，配置即 JSON | 项目图 + 插件推断任务 |
| 配置量 | 一个 `turbo.json` | `nx.json` + 各项目配置（或被插件推断） |
| 学习曲线 | 半天 | 一周起 |
| 任务识别 | 显式声明，不猜 | 插件推断（自动识别 vite / vitest / eslint） |
| 代码生成 | 无 | 强（generator + `nx migrate`） |
| 版本发布 | 外挂 changesets | 内置 `nx release` |
| 分布式执行 | 只做远程缓存 | Nx Cloud / 分布式任务执行 |
| 非 JS 技术栈 | 2.11 起实验性支持 Rust / Python / Go | 插件体系（Gradle、.NET 等） |
| 适合 | 10 – 100 个包，前端为主 | 多技术栈、需要生成器与统一 release |

### 2. 怎么选：看你要不要"框架感知"

```mermaid
flowchart TD
    A["要不要上任务编排工具"] --> B{"包数量"}
    B -- "少于 5" --> C["先别上<br/>pnpm -r 加几个 script 就够"]
    B -- "5 到 100" --> D{"只有 JS / TS"}
    B -- "超过 100 / 多技术栈" --> E["Nx<br/>插件 + 生成器 + nx release"]
    D -- "是" --> F["Turborepo<br/>一个 turbo.json 讲清全部"]
    D -- "否，还有 Rust / Python / Go" --> G{"能接受实验特性"}
    G -- "能" --> H["Turborepo 2.11+<br/>统一多语言任务图"]
    G -- "不能" --> E
```

> 图注：三条分支的落点都不是"更好"，而是"更匹配"。包少于 5 个时上任何编排工具都是负债——你会花一周配置，换回每天 3 秒。

**选 Turborepo，如果：**

- 你的仓库就是"一堆前端包 + 几个 app"
- 你希望出问题时能自己 debug，而不是读插件源码
- 团队里没人愿意长期维护基建

**选 Nx，如果：**

- 仓库跨技术栈（前端 + BFF + 移动端 + 甚至 Gradle）
- 你需要"生成器"作为标准化的载体（这正好接上一篇的主题）
- 你需要统一的 `nx release` 管理版本与 changelog
- 已经有人懂 Nx，且愿意长期养

**两个都别选，如果：**

- 包数量 < 5。`pnpm -r` 加几个 script 就够了，上编排工具是纯负债

一句话总结：**Turborepo 是"任务运行器 + 缓存"，Nx 是"工作区平台"。** 前者是工具，后者是体系。工具便宜，体系贵，但体系能解决工具解决不了的问题——前提是你真的有那么复杂的问题。

顺便说一句 Lerna：它在 2022 年由 Nx 团队接手维护，本质已经变成 Nx 的一层壳。新项目没有理由从它开始。

## 八、版本与发布：changesets

### 1. 两个问题必须分开

- **本地怎么引用** → workspace 协议（第三节）
- **对外怎么发版** → changesets

把这两件事混在一起，是很多团队 monorepo 发布流程崩掉的起点。

### 2. fixed vs independent：版本策略的唯二选择

| 模式 | 行为 | 适合 |
| --- | --- | --- |
| `fixed` | 组内所有包同版本，任一包变更则全体 +1 | 设计系统、SDK 套件（版本必须对齐） |
| `independent` | 各包独立版本 | 互不相关的工具包集合 |
| `linked` | 版本号联动但允许不同 | 过渡期，少用 |

**版本风暴**是 independent 模式的必然结局：20 个包，一次重构产生 20 个 changeset、20 个新版本号、20 条 changelog、20 次发布。评审的人看不过来，用的人也不知道该升哪个。

`fixed` 组是唯一实用的收敛手段。把"必须同版本"的包圈成一组（比如 `ui` + `icons` + `tokens`），组内一次发版、一个版本号、一份 changelog。

### 3. 配置

```json
{
  "$schema": "https://unpkg.com/@changesets/config@3.1.0/schema.json",
  "changelog": ["@changesets/changelog-github", { "repo": "acme/frontend" }],
  "commit": false,
  "fixed": [["@acme/ui", "@acme/icons", "@acme/tokens"]],
  "access": "restricted",
  "baseBranch": "main",
  "updateInternalDependencies": "patch",
  "privatePackages": { "version": true, "tag": false },
  "bumpVersionsWithWorkspaceProtocolOnly": true
}
```

三个字段值得解释：

- **`privatePackages.version: true`**：让私有包也参与版本推进。不开这个，内部依赖的 `^` 范围永远对不上，`pnpm publish` 时会出现"依赖的版本不存在"
- **`updateInternalDependencies: "patch"`**：内部依赖变更时，自动 patch 一下依赖方的版本，避免"我依赖的包升了但我的 `package.json` 还指着旧范围"
- **`bumpVersionsWithWorkspaceProtocolOnly: true`**：只推进用 workspace 协议声明的依赖，防止误伤外部包

### 4. CI：版本 PR 模式

```yaml
name: release
on:
  push:
    branches: [main]

jobs:
  release:
    runs-on: ubuntu-latest
    permissions:
      contents: write
      pull-requests: write
    steps:
      - uses: actions/checkout@v4
        with:
          fetch-depth: 0
      - uses: pnpm/action-setup@v4
      - uses: actions/setup-node@v4
        with:
          node-version: 22
          cache: pnpm
      - run: pnpm install --frozen-lockfile
      - uses: changesets/action@v1
        with:
          version: pnpm changeset version
          publish: pnpm release
          commit: "chore: version packages"
        env:
          GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
          NPM_TOKEN: ${{ secrets.NPM_TOKEN }}
```

```json
{
  "scripts": {
    "release": "turbo run build --filter='./packages/*' && changeset publish"
  }
}
```

`changesets/action` 的工作方式值得理解，不然会一脸懵：**它不直接发版**。有未消费的 changeset 时，它开一个"Version Packages" PR；这个 PR 合并后，它才执行 `publish`。

这个设计的好处是：**发版变成了一个可评审的 PR**。版本号、changelog 都能被人看一眼再合。

一个必须注意的点：`publish` 前一定要先构建。`changeset publish` 发的是 `package.json` 里 `files` 指向的目录，没构建就是发空包——而且 npm 上撤不回来。

### 5. 快照版本：给联调用的"临时发版"

```bash
changeset version --snapshot canary
changeset publish --tag canary
```

产出 `0.0.0-canary-20261204` 这样的版本，带 `canary` dist-tag，不会影响 `latest`。业务方要提前联调新组件时用它，比"你先把分支拉下来 build 一下"体面得多。

## 九、CI 与部署：从 affected 到镜像

### 1. 流水线分四层

```
install（pnpm store 缓存）
  → affected 计算（git diff + 包图）
    → 任务执行（turbo 缓存）
      → 部署（prune + 镜像）
```

每一层都有独立的缓存，也都有独立的失效条件。把它们的失效条件搞混，就会出现"代码改了但镜像没变"这种玄学问题。

### 2. GitHub Actions 骨架

```yaml
name: ci
on: [pull_request]

jobs:
  verify:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
        with:
          fetch-depth: 0
      - uses: pnpm/action-setup@v4
      - uses: actions/setup-node@v4
        with:
          node-version: 22
          cache: pnpm
      - run: pnpm install --frozen-lockfile
      - run: pnpm turbo run lint typecheck test build --filter='...[origin/main]'
        env:
          TURBO_TOKEN: ${{ secrets.TURBO_TOKEN }}
          TURBO_TEAM: ${{ vars.TURBO_TEAM }}
```

`--frozen-lockfile` 不是可选项。CI 上允许 lockfile 被改写，等于允许"构建时的依赖和评审时的依赖不是同一份"。

### 3. Docker：`turbo prune` 是必需品

monorepo 直接打镜像有两个坑：镜像里塞进了整个仓库；`node_modules` 里有一半是别的 app 的依赖。

`turbo prune` 解决第一个问题——它把仓库裁剪成"目标 app + 它真正需要的包"：

```dockerfile
FROM node:22-alpine AS base
RUN corepack enable
WORKDIR /repo

# 1. 裁剪：只保留 web 及其依赖闭包
FROM base AS prepare
COPY . .
RUN pnpm dlx turbo prune @acme/web --docker --production

# 2. 装依赖：先只复制清单，让这一层可缓存
FROM base AS deps
COPY --from=prepare /repo/out/json/ .
COPY --from=prepare /repo/out/pnpm-lock.yaml ./pnpm-lock.yaml
COPY --from=prepare /repo/out/pnpm-workspace.yaml ./pnpm-workspace.yaml
RUN pnpm install --frozen-lockfile --prod

# 3. 构建
FROM base AS build
COPY --from=prepare /repo/out/full/ .
COPY --from=deps /repo/node_modules ./node_modules
RUN pnpm turbo run build --filter=@acme/web
```

三个关键点，每个都对应一次真实的踩坑：

- **必须复制 `pnpm-workspace.yaml`**。pnpm 11 起，几乎所有设置都在这个文件里；不复制，`pnpm install` 读不到 workspace 配置，`catalog:` 直接解析失败
- **`--production`（2.11+）**：把只通过 `devDependencies` 可达的内部包剔出裁剪结果，镜像更小
- **`out/json` 先复制、`out/full` 后复制**：依赖层只随 lockfile 变，代码改动不会击穿这一层。反过来写，每次改代码都要重装依赖

### 4. 三层缓存，三套失效条件

| 层 | 缓存什么 | 什么时候失效 |
| --- | --- | --- |
| pnpm store | tarball | lockfile 变化 |
| turbo cache | 任务产物 | `inputs` / hash 变化 |
| Docker layer | `node_modules` | lockfile + `pnpm-workspace.yaml` 变化 |

把它们混在一起想，就会出现这种对话："我明明改了代码，为什么镜像里还是旧的？"——因为你改的是 `out/full` 那层，而依赖层被缓存了，构建步骤压根没跑。

## 十、迁移与拆分：怎么进，怎么出

### 1. 进入：渐进式，四步

| 阶段 | 做什么 | 验收标准 |
| --- | --- | --- |
| Phase 0（1 天） | 只做 workspace + catalog，不上 turbo | `pnpm install` 通过，所有包能构建 |
| Phase 1（1 周） | 加 turbo，只缓存 `build` / `test` | 本地二次构建 < 10 秒 |
| Phase 2（2 周） | 远程缓存 + CI affected | PR 的 p95 < 8 分钟 |
| Phase 3（1 个月） | 边界执法 + changesets | 违规数归零，发版走版本 PR |

**反模式：大爆炸迁移。** 一次性把 8 个仓库搬进来 + 同时换构建工具 + 同时改发布流程。三个月后你会回滚，而且回滚得不干净——留下一半新一半旧的中间态，比不改更糟。

正确的做法是**每一步都能独立回滚**：workspace 出问题，退回多仓；turbo 出问题，`pnpm -r` 顶上；changesets 出问题，手工发版。

### 2. 拆分：什么信号说明该拆了

monorepo 不是单向路。以下信号出现两个以上，就该认真考虑拆：

- 一个 PR 的 CI 排队稳定超过 20 分钟，且不是缓存问题
- 团队开始说"我们的包不想被别人随便改"——**治理需求超过了协作需求**
- 发布节奏差异到无法调和（一天 10 次 vs 一季度 1 次）
- 权限或合规要求物理隔离
- 克隆超过 2GB，或包数超过 500（工具舒适区边缘）

拆的时候有一条原则：**拆的是变更频率，不是依赖关系。** 把共享包发布到私有 registry，让下游正常依赖它，而不是一刀切断——否则你会从"大泥球"退化成"分布式泥球"，比原来更糟。

### 3. 混合形态：polyrepo of monorepos

100 人以上的组织，最常见的稳态不是"一个大仓"，也不是"一堆单包仓"，而是：

```
platform-frontend/      # 设计系统 + 基建，一个 monorepo
team-order/             # 订单域，一个 monorepo（3 个 app + 5 个包）
team-growth/            # 增长域，一个 monorepo
```

每个团队一个仓，仓内多包。团队内享受原子变更，团队间通过私有 registry 依赖。**这通常比"全公司一个大仓"更可持续**——因为组织边界本来就是真实存在的，用仓库去对抗它，成本极高。

## 十一、落地路线与反模式

### 1. 如果只能做三件事

第十节讲的是时间线，这里讲的是优先级——资源只够做三件事时，按这个顺序做。

**第一件事（一周）：把依赖收干净。** workspace + catalog + 严格 `node_modules`。目标是"同一个库全仓一个版本"，把幽灵依赖清零。

**第二件事（两周）：把时间打下来。** turbo + 远程缓存 + CI affected。目标是 PR 的 p95 从 20 分钟降到 8 分钟以内。这一步的 ROI 最高，也最容易看到效果。

**第三件事（一个月）：把边界立起来。** 三层执法 + changesets。目标是"新人想违规也违不了"，发版变成一个有评审的 PR。

### 2. 度量：五个数就够了

| 指标 | 目标 | 说明 |
| --- | --- | --- |
| 冷 install | < 3 分钟 | 超过说明依赖太多或缓存没配 |
| 热 install | < 10 秒 | 超过说明 lockfile 在抖 |
| PR CI p50 / p90 | < 5 / < 12 分钟 | p90 才是开发者真实感受 |
| turbo 缓存命中率 | > 70% | 低于 50% 说明 `inputs` 有问题 |
| 边界违规数 | 0 | 进 CI 门禁，不为零就阻断 |

再加一个观察值：**跨包 PR 占比**。它直接反映耦合度——如果 80% 的 PR 都要改三个以上的包，说明你的包切分有问题，包太小或者职责不清。

### 3. 反模式清单

| 反模式 | 症状 | 后果 |
| --- | --- | --- |
| 没有 affected 的 monorepo | 每个 PR 全量构建 | 开发者开始绕过 CI |
| 只有目录没有边界 | 任何包能 import 任何包 | 改一个包炸全部，affected 失效 |
| `ui` 包上帝化 | 业务组件全塞进去 | 发布节奏被一个包绑死 |
| catalog 塞满所有依赖 | 变成第二个 lockfile | 升级冲突集中爆发 |
| 用 monorepo 掩盖组织问题 | 三个团队共享一个包 | 谁都不敢改，最后各自 fork |
| 过早 monorepo | 3 个项目合仓 | 收益为零，成本立现 |
| 大爆炸迁移 | 一次搬完 + 同时换工具链 | 三个月后回滚 |
| 只做缓存不看正确性 | 命中率很高，偶发线上错 | 比慢更危险，且极难排查 |

最后一条值得再强调一次：**快的错误比慢的正确更贵。** 缓存和 affected 都是"用正确性换速度"的交易，前提是你的依赖图和 `inputs` 是对的。这个前提不成立时，它们会把 bug 变成玄学。

## 十二、总结

收拢成七句话：

- **monorepo 不是取消边界，是把边界从物理隔离换成逻辑约束 + 机器执法。** 约束不会消失，只会转移；转到人的自觉上，就等于没有
- **收益局部、成本全局**，这是 monorepo 的组织难题。工具的全部意义是把成本压到接近零，让不等式翻转
- **pnpm 的价值是确定性**：严格 `node_modules` 消灭幽灵依赖，workspace 协议让本地包像发布包一样被消费，catalog 把版本收敛到一行
- **边界必须可执行**。三层执法：pnpm 的严格结构（免费）、`turbo boundaries`（几乎免费）、`dependency-cruiser`（表达力最强）。只写你被咬过的规则
- **缓存的第一原则是正确性**。`inputs` 漏一个环境变量、`outputs` 漏一个目录，你会得到"很快的错误结果"，而它比慢更难查
- **affected 的准确性等于依赖图的准确性**，依赖图来自声明。所以边界执法是 CI 正确性的前置条件，不是代码洁癖
- **发布用 changesets 管版本意图，用 workspace 协议管本地引用**。`fixed` 组收敛版本风暴；版本 PR 让发版可评审；`publish` 前必须构建

还有一句观念层面的：**monorepo 是一个"用工具换协作"的交易，不是一种先进架构。** 交易划不划算，取决于你的耦合度和你的工具成熟度——两者都到位，它能让一个 200 人的前端组织像一个人一样改代码；两者缺一，它就是一台匀速向全公司收税的机器。

边界立起来之后，下一个问题会自然冒出来：这些包里的代码，到底该长什么样？缩进几个空格、import 顺序怎么排、什么写法必须被拦在 CI 之外——这些看似琐碎的约定，是边界之后唯一还能低成本统一的东西。这就是下一篇《代码规范与质量门禁——ESLint、Prettier 与 Git Hooks》要讲的：规则怎么分层、格式化与 lint 的职责边界、以及如何让"不合规"在提交前就被拦住，而不是在评审时靠人提醒。

> 核验来源（访问日期：2026-12-04）：[pnpm Catalogs 文档](https://pnpm.io/catalogs)、[pnpm 设置（pnpm-workspace.yaml）](https://pnpm.io/zh/11.x/settings)、[pnpm 从 v10 迁移](https://pnpm.io/migration)、[pnpm 从 v11 迁移](https://pnpm.io/migration-v11)、[Turborepo 文档：boundaries](https://turborepo.dev/docs/reference/boundaries)、[Turborepo 2.11 发布说明](https://turborepo.dev/blog/2-11)、[Turborepo 版本历史](https://turbo.build/blog)、[Nx Changelog](https://nx.dev/changelog)。文中版本基线为 pnpm 12.26、Turborepo 2.11.13、Nx 24.1、@changesets/cli 3.1（查询自 npm registry）；关于团队规模、耗时与成本的数字为经验区间，不是行业统计值，请按自身情况校准。
