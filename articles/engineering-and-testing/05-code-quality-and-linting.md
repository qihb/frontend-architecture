# 第五篇：代码规范与质量门禁——ESLint、Prettier 与 Git Hooks

**核心要点：**

- 团队风格不统一、低级错误频发，导致代码质量下降，用 Prettier+stylelint 管格式、ESLint 管质量、TypeScript 管类型，三层各司其职
- 规范靠自觉难落地，用 husky + lint-staged + commitlint 提交前拦截
- 历史项目一次整改不现实，用 precise-commits、eslint-plugin-diff 渐进式优化；warning 设数量预算、只减不增
- 门禁与体验的平衡：阻断 vs 警告分级、错误的豁免流程

**这篇适合谁看：**

- 团队里"缩进 2 格还是 4 格"还在评审会上争论，或者规范文档写了没人执行的同学
- 想给老仓库上 lint 门禁，但一跑全量报出几千个 error、不知道从哪下手的同学
- 要为多个项目设计统一规范、并让规范"机器执法"而不是"人肉提醒"的架构或基建负责人

## 一、开篇：一场没有赢家的评审会

一个很普通的一小时。

评审会上讨论的不是这段代码对不对，而是：

- "这里为什么用单引号？我们不是约定双引号吗？"
- "import 顺序能不能排一下？"
- "这个函数 120 行，要不要拆？"
- "上次说的 `==` 换 `===`，你怎么又用了？"

一个小时里，讨论风格的占四十分钟，讨论逻辑的占二十分钟——而逻辑的部分，一半还是在重复"上次评审说过的问题"。

这就是没有机器执法的团队的日常。**规范写在文档里，等于规范不存在**：文档不会在 `git commit` 的那一刻拦住任何人，它只在评审会上变成人肉审查的成本，并且以"这次算了"的速度腐化。

问题拆开看其实是三层，很多人习惯把它们搅在一起：

1. **风格层**：缩进、引号、折行、import 顺序。这类问题零逻辑含量，却占用了最多的人类注意力
2. **质量层**：未使用的变量、忘掉的 `await`、`useEffect` 依赖缺失、危险的 `==`。这是真正的 bug 来源
3. **类型层**：契约对不对、null 会不会逃逸、接口改了调用方知不知道。这是运行时事故的主要来源

这三层各有专门的工具、各有最佳执法点、各有不同的失败表现。**把它们搅在一起的下场是：格式问题被当成质量问题去争论，质量问题被格式问题的噪音淹没。**

所以这篇文章的主线是两句话：

1. **把三层分开，每层配一个工具、一个执法点**——Prettier 管格式，ESLint 管质量，TypeScript 管类型
2. **把执法点尽量前移**——IDE 提示 → 提交拦截 → CI 门禁，越靠左修复越便宜，但只有 CI 是无法绕过的最终防线

## 二、先分家：格式、质量、类型是三件事

### 1. 三层分工表

| 层 | 工具 | 管什么 | 明确不管什么 | 执法点 | 失守的表现 |
| --- | --- | --- | --- | --- | --- |
| 格式 | Prettier（+ stylelint） | 缩进、引号、折行、尾逗号、CSS 属性顺序 | 命名、结构、逻辑正确性 | 编辑器 format on save + CI `--check` | 评审里的风格噪音、无意义的 diff |
| 质量 | ESLint | 未用变量、危险写法、hooks 依赖、a11y | 格式（关给 Prettier）、类型推断 | pre-commit + CI 门禁 | 低级 bug 进主干 |
| 类型 | tsc | 类型错误、契约一致性、null 逃逸 | 任何风格问题 | CI 单独一步（`tsc --noEmit`） | 运行时 `undefined is not a function` |

![三层分工：Prettier 管格式、ESLint 管质量、TypeScript 管类型，每类问题只有一个 owner 和一个执法点](./images/05-three-layers.svg)

> 图注：三块面板的着重点不一样——Prettier 失守的代价是"评审噪音"，ESLint 失守的代价是"低级 bug"，tsc 失守的代价是"运行时事故"。代价不同，所以执法点也不同：格式靠编辑器就近消灭，质量和类型必须有 CI 兜底。

### 2. 为什么不让 ESLint 一把抓

历史上 ESLint 确实兼管过格式（`semi`、`quotes`、`indent` 这一批 stylistic 规则），现在也还能管。但把格式交回 Prettier，是过去几年整个生态的共识，理由有三个，都很实际：

**第一，职责模型不同。** Lint 的模型是"逐条规则扫描 AST，发现问题报错"；格式化的模型是"解析后按配置重新输出代码"。前者天然不擅长"重排整个文件"，`indent` 类规则曾长期是 ESLint 性能黑洞和误报重灾区。

**第二，修复质量不同。** ESLint 的 `--fix` 是逐条规则打补丁，多条格式规则互相打架时会产生反复横跳的产物；Prettier 是整文件重新输出，幂等且稳定。**"格式化"只有一份真相时，才不会有两种都"对"的结果。**

**第三，覆盖面不同。** Prettier 顺带格式化 JSON、Markdown、YAML、CSS——ESLint 管不到这些文件。团队里总得有第二个工具，不如让格式的真相只有一个。

做法是给 ESLint 装上 `eslint-config-prettier`，把所有与 Prettier 冲突的格式规则一键关掉：

```bash
pnpm add -D eslint-config-prettier
```

```js
// eslint.config.js（flat config，ESLint 9 起的唯一配置体系）
import eslint from '@eslint/js';
import prettier from 'eslint-config-prettier/flat';

export default [
  eslint.configs.recommended,
  // ...你的其他配置
  prettier, // 必须放最后，覆盖前面所有格式类规则
];
```

注意两点：

- **`eslint-config-prettier` 只负责"让两者不打架"，它不做任何格式化**。格式化永远是 Prettier 的事
- 另一个常见选择 `eslint-plugin-prettier`（把 Prettier 当成一条 ESLint 规则跑）**不推荐**：它让格式问题以 lint error 的形式出现，等于重新把两层搅在一起，而且性能差、和编辑器的 format on save 双重报告。官方文档现在也建议只用 `eslint-config-prettier`

如果团队真的不打算用 Prettier、想让 ESLint 独自接管格式，用社区维护的 [`@stylistic/eslint-plugin`](https://eslint.style/)（官方 stylistic 规则集退役后的继任者），别再依赖 ESLint 内置的那批标记废弃的规则。

### 3. 为什么不让 typescript-eslint 顺便查类型

typescript-eslint 的规则再强，**它不是类型检查器**。`tsc --noEmit` 和 ESLint 是两个不同的进程、不同的职责：

- `tsc` 回答"程序能不能编译、契约有没有被破坏"——这是**正确性**问题，必须全量、必须阻断
- typescript-eslint 回答"类型系统之上还有哪些坏味道"（如 `no-floating-promises`：忘记 await 的 Promise）——这是**质量**问题，按规则分级执法

带类型信息的 lint（type-aware linting）比普通 lint 慢一个数量级，所以要注意它的配置姿势。typescript-eslint v8 提供 `projectService`，比手写 `project` 路径快且不容易配错：

```js
import tseslint from 'typescript-eslint';

export default tseslint.config(
  ...tseslint.configs.recommended,          // 不带类型信息，快
  {
    files: ['**/*.{ts,tsx}'],
    extends: [tseslint.configs.recommendedTypeChecked], // 带类型信息，慢但值钱
    languageOptions: {
      parserOptions: {
        projectService: true,
        tsconfigRootDir: import.meta.dirname,
      },
    },
  },
);
```

一条实用的分级经验：**recommended 层级可以全量常开；type-checked 层级的规则（尤其是 `no-floating-promises` 这种能拦住真实事故的）值得单独设为 error，但跑在只查变更文件的模式下**——怎么做到，见第六节。

## 三、ESLint：flat config 时代的组织方式

### 1. 配置本身要变成"内部包"

上一篇讲 monorepo 时提到 `packages/config`。规范配置是它最典型的内容：**eslint / prettier / tsconfig 三份配置，做成三个内部包，让所有项目像装依赖一样装规范。**

```text
packages/
└── config/
    ├── eslint-config/     # @acme/eslint-config
    │   ├── base.js        # 所有项目共用的底座
    │   ├── react.js       # React 项目叠加
    │   └── package.json
    └── prettier-config/   # @acme/prettier-config
```

```js
// packages/config/eslint-config/base.js
import eslint from '@eslint/js';
import tseslint from 'typescript-eslint';
import prettier from 'eslint-config-prettier/flat';

export default tseslint.config(
  { ignores: ['**/dist/**', '**/coverage/**', '**/.next/**'] },
  eslint.configs.recommended,
  ...tseslint.configs.recommended,
  prettier,
);
```

```js
// packages/config/eslint-config/react.js
import reactHooks from 'eslint-plugin-react-hooks';

export default [
  {
    files: ['**/*.{ts,tsx}'],
    plugins: { 'react-hooks': reactHooks },
    rules: {
      ...reactHooks.configs.recommended.rules,
      // react-hooks/exhaustive-deps 是质量层性价比最高的规则之一
    },
  },
];
```

业务项目消费：

```js
// apps/web/eslint.config.js
import { base, react } from '@acme/eslint-config';

export default [...base, ...react];
```

这样组织有三个收益，全都在一年后才显形：

- **升级一次，全仓生效**：ESLint 大版本升级、规则调整，改一个包
- **新项目零配置起步**：接第三篇的脚手架，模板里 `@acme/eslint-config` 直接在依赖里
- **规则有 Single Source**：想讨论"我们要不要禁 `any`"，讨论对象是一份代码，不是一个散落在 20 个仓库的 `.eslintrc`

### 2. error / warn / off 是三种承诺

规则分级不是"严重程度"的标注，是三种不同的工程承诺，写错了会被团队用脚投票：

| 级别 | 承诺 | 用在哪 |
| --- | --- | --- |
| `error` | **违反就阻断**。CI 门禁、pre-commit 都会拦 | 少数真正咬过人的规则；新项目全量规则 |
| `warn` | **记录但不阻断**。必须配数量预算（第七节） | 历史项目的存量违规、有争议的新规则试行期 |
| `off` | **明确不做**。要在配置注释里写明原因 | 有意关掉的规则，比如与团队流程冲突的 |

三条配套纪律：

- **`warn` 不是终点**。每个 warn 都要有通往 error 的路径（预算递减），永远停在 warn 的规则最终会被集体无视
- **`off` 要写注释**。`'no-explicit-any': 'off' // 渐进迁移期，见 issue #98`——没有注释的 off，半年后没人敢重新打开
- **error 的数量要克制**。门禁的价值在于"红了就必须处理"，如果 error 常态化到人人习惯性找豁免，整个门禁就死了

## 四、Prettier：让格式之争彻底消失

### 1. 配置：小到没有讨论空间

Prettier 的哲学是**可配置项越少越好**，这也是它比"美化工具"强的根本原因：配置空间小，争议空间就小。

```json
{
  "printWidth": 100,
  "singleQuote": true,
  "trailingComma": "all",
  "endOfLine": "lf"
}
```

```ini
# .editorconfig —— 跨编辑器的底线，和 Prettier 配置保持同源
root = true

[*]
charset = utf-8
end_of_line = lf
insert_final_newline = true
indent_style = space
indent_size = 2
```

两件事值得强调：

- **`.editorconfig` 不是可选项**。它覆盖 Prettier 管不到的场景（终端里的编辑、非代码文件），而且 IDE 原生支持。两份配置不同源，会出现"保存后行尾符又变回去"的灵异现象
- **`endOfLine: "lf"` + 仓库加一个 `.gitattributes`（`* text=auto eol=lf`）**，能一次性终结 Windows 同事的 CRLF 之战。这在混合团队里是必配项

### 2. 执法：编辑器消灭 95%，CI 消灭剩下 5%

格式的执法点设计成两层：

**编辑器层（format on save）**：`.vscode/settings.json` 提交进仓库（配合第三篇的统一脚手架）：

```json
{
  "editor.formatOnSave": true,
  "editor.defaultFormatter": "esbenp.prettier-vscode",
  "editor.codeActionsOnSave": {
    "source.fixAll.eslint": "explicit"
  }
}
```

**CI 层（`--check`）**：只检查、不修改：

```bash
pnpm exec prettier --check .
```

`--check` 对 CI 的意义在于**零副作用**：它不会改文件、不会产生第二个 commit（"style: format" 这种污染 git blame 的提交），不合规就直接红。format on save 能覆盖规范的人，CI 上这步对他们是免费的；覆盖不住的人（改配置、用其他编辑器），CI 是底线。

### 3. stylelint：CSS 也要有 lint

样式经常被这套体系漏掉。stylelint 管两类事，都不是格式问题（那是 Prettier 的）：

- **防弃用**：拦截已废弃的 CSS 属性写法、过时的浏览器 hack——在多浏览器、多端场景下这是真实的事故来源
- **防混乱**：属性书写顺序、颜色值统一用变量、限制 `!important`——这类规则在大型样式代码库里价值明显

```json
{
  "extends": ["stylelint-config-standard"],
  "rules": {
    "declaration-property-value-no-unknown": null,
    "declaration-block-no-redundant-longhand-properties": null,
    "no-descending-specificity": null
  }
}
```

接入方式和 ESLint 完全同构：进 lint-staged、进 CI、配置收进 `@acme` 内部包。Tailwind 项目里 stylelint 的存在感下降（大量样式进了 class），但组件库和自研样式体系里它仍然值得开。

## 五、Git Hooks：把拦截点前移到提交

### 1. 执法点排队：从左到右，成本递减

前四节解决"规则是什么"，这一节解决"在哪执行"。同一套规则，有四个拦截点：

![门禁拦截链：IDE 实时、pre-commit、pre-push、CI 四个拦截点，越靠左反馈越快修复越便宜，越靠右越接近必然执行](./images/05-commit-gates.svg)

> 图注：注意右下角那个箭头——pre-commit 可以被 `--no-verify` 绕过，pre-push 可以被 `git push --no-verify` 绕过，所以 CI 是唯一"必然执行"的点。但不要因为 CI 兜底就砍掉本地门禁：反馈每前移一格，修复成本就降一个量级，这是体验与强制力之间的结构性关系。

### 2. husky + lint-staged：秒级、只查该查的

husky v9 的安装已经简化成三步（老教程里"修改 `.husky/_/husky.sh`"的写法已废弃）：

```bash
pnpm add -D husky lint-staged
pnpm pkg set scripts.prepare="husky"
pnpm exec husky init
```

```bash
# .husky/pre-commit —— 里面只写命令，不需要再 source 任何脚本
pnpm exec lint-staged
```

lint-staged 的关键是**只处理 staged 文件**——这是 hook 速度的生命线：

```json
{
  "lint-staged": {
    "*.{js,jsx,ts,tsx}": ["eslint --fix --max-warnings=0", "prettier --write"],
    "*.{css,scss}": ["stylelint --fix", "prettier --write"],
    "*.{json,md,yml,yaml}": ["prettier --write"]
  }
}
```

三个容易踩的细节：

- **`prettier --write` 放在 `eslint --fix` 之后**，保证两者对同一文件的修改不打架（eslint 先修语义，prettier 最后统一格式）
- **`--max-warnings=0` 写在 pre-commit 里**：staged 的代码必须是零 warning 的。这是第七节"只减不增"棘轮的左端起点
- **hook 必须"秒级"**。如果有人在 pre-commit 里跑全量测试或全量 build，commit 从 1 秒变 3 分钟，团队会开始用 `--no-verify`，然后整个 hook 体系名存实亡。**hook 里只放与本次提交的文件强相关、且能在 10 秒内跑完的检查**

### 3. commitlint：提交信息也是契约

```bash
pnpm add -D @commitlint/cli @commitlint/config-conventional
```

```js
// commitlint.config.js
export default { extends: ['@commitlint/config-conventional'] };
```

```bash
# .husky/commit-msg
pnpm exec commitlint --edit "$1"
```

conventional commits（`feat:` / `fix:` / `chore:` …）的价值不在"好看"，在它是**机器可读的历史**：

- 自动生成 changelog、自动决定版本号（上一篇 changesets 的版本意图有相当一部分团队改由 commit 驱动）
- `git log --grep='^fix'` 能可靠地拉出某次线上问题相关的全部提交
- 评审时看 commit 标题就能判断这次改动的影响面

和所有规范一样，commitlint 的意义不在于 100% 合规，在于**让"乱写"从默认变成需要刻意绕过**——刻意绕过是留痕的，留痕就可以治理。

### 4. `--no-verify`：留着这扇门，但要看得见谁在走

pre-commit 一定绕得过，这不是缺陷，是设计（想象 `git commit --amend` 改历史提交时被 hook 卡住的场景）。正确姿势不是堵死，而是**让它留痕**：

- CI 里跑同一套检查（下一节），绕过本地的人会在 CI 被拦——本地快查只是提前了一次
- 如果发现某个同事高频绕过，先查 hook 是不是太慢或者误报率太高——**高频绕过是门禁设计失败的信号，不是纪律问题**

## 六、历史项目：渐进式收敛

### 1. 先做决策：这个仓库处在哪个阶段

新仓库和历史仓库的接入门禁，是完全不同的两套打法：

```mermaid
flowchart TD
    A["接入质量门禁"] --> B{"新仓库还是历史仓库"}
    B -- "新仓库" --> C["全量规则置 error<br/>CI 阻断 + 本地 hook 一步到位"]
    B -- "历史仓库" --> D{"存量违规能否短期清零"}
    D -- "能（几百条以内）" --> E["一次专项清理后全量门禁"]
    D -- "不能（几千条）" --> F["eslint-plugin-diff 只查变更行<br/>存量标 warning 记入预算"]
    F --> G["预算只减不增<br/>每次专项治理降一档"]
    G --> H["预算归零后<br/>规则转 error、撤掉 diff 模式"]
```

> 图注：两条路径的分叉点不是"违规总数"，而是"清零成本"。几百条以内，一次专项半天搞定，不值得引入渐进机制的复杂度；几千条，任何"一次整改"都会变成烂尾。

### 2. 只查变更行：eslint-plugin-diff

历史仓库上全量 lint 门禁的死局：一开就是几千个 error，CI 常态化红，然后大家给 CI 挂上"允许失败"，门禁归零。

eslint-plugin-diff 的解法是**只对变更行报错**——存量代码继续烂着，但"新增的烂"归零：

```js
// eslint.config.js —— CI 用 diff 模式
import diff from 'eslint-plugin-diff';
import { base, react } from '@acme/eslint-config';

export default [
  ...base,
  ...react,
  ...diff.configs['flat/ci'], // CI 环境自动只查与目标分支相比的变更行
];
```

```yaml
# CI 里显式指定基线（不依赖 CI 平台的自动探测时）
- run: pnpm exec eslint . --max-warnings=0
  env:
    ESLINT_PLUGIN_DIFF_COMMIT: origin/main
```

它提供三种模式，按场景选：

| 模式 | flat config | 场景 |
| --- | --- | --- |
| `diff` | `configs["flat/diff"]` | 本地：只查工作区相对 `HEAD` 的变更 |
| `ci` | `configs["flat/ci"]` | CI：PR 只查相对目标分支的变更，本地全量 |
| `staged` | `configs["flat/staged"]` | pre-commit：只查 staged 文件 |

两个使用要点：

- **`ci` 模式在本地自动退化为全量**（`CI` 环境变量没设时不做 diff 过滤），所以"本地全量、CI 只查变更"这套配置是同一份文件，不需要维护两套
- **它按"行"过滤，不是按"文件"**：改了一行，只对这一行报错。同文件里其他行的存量违规不会冒出来。这正好符合"新欠的钱还，旧账挂账"的策略

顺带说明核心要点里提到的 precise-commits：它解决的是同一个问题（只格式化/检查变更部分），但**自 2019 年起未再更新**，新项目不建议引入；ESLint 侧用 eslint-plugin-diff，Prettier 侧依赖范围本来就小（CI `--check` 全量即可，格式违规可以用 `prettier --write` 一次性清零）。

### 3. warning 预算：一道只许降、不许升的棘轮

存量违规不能清零时，把它们全部标成 `warn` 并**记总账**，然后用 CI 强制总账只减不增：

![warning 预算棘轮：存量违规冻结为 warning 并记入预算，每次专项治理降一档，任何新增直接红](./images/05-warning-budget.svg)

> 图注：阶梯的每一级下降都对应一次专项治理（比如"这个迭代把 no-floating-promises 的存量清掉"），而不是"有空再说"。最关键的机制是那个红色箭头——任何人想调高预算，都要在 code review 里公开地解释，这让"新增"从无感变成需要辩护的行为。

实现只需要三样东西：

```json
// package.json
{
  "scripts": {
    "lint:ci": "eslint . --max-warnings 800"
  }
}
```

```yaml
# CI：一个独立的"预算检查"步骤
- run: pnpm exec eslint . --format json --output-file lint-report.json
- run: node scripts/check-lint-budget.mjs   # 对比 lint-report.json 与预算文件
```

```jsonc
// lint-budget.json —— 进 git，改动必须走 review
{ "warnings": 800, "reviewedAt": "2026-12-01" }
```

棘轮的运转规则：

1. **预算值存进 git，调低随便，调高必须评审**——CI 脚本只允许 `新预算 ≤ 旧预算`
2. **每个迭代的专项治理降一档**（800 → 700 → 450……），降档方式通常是"把某条规则的存量清零后升级为 error，然后把它从 warn 总账里摘出去"
3. **pre-commit 侧配合 `--max-warnings=0`**：预算管存量，零容忍管增量，两端合拢后总账自然下降

### 4. 一个被验证过无数次的排序

历史项目接入时，规则的启用顺序建议按"性价比"排：

| 优先级 | 规则类型 | 理由 |
| --- | --- | --- |
| 第一批 | `no-unused-vars`、`eqeqeq`、`prefer-const`、react-hooks 全套 | 自动修复率高、争议为零、能拦真实 bug |
| 第二批 | `no-floating-promises`、`no-misused-promises`（type-aware） | 拦的是事故级问题，但需要渐进清理存量 |
| 第三批 | 架构类（`no-restricted-imports`、boundaries） | 接上一篇的依赖治理，防止模块反向依赖 |
| 最后 | 纯风格偏好类（命名、复杂度上限） | 争议最大、机器判断最弱，先 warn 观察采纳率再定 |

**第一批当周生效，最后一批可能永远停在 warn**——这是正常的，门禁不是规则越多越好，是规则越"被信任"越好。

## 七、豁免：有纪律的逃生门

任何门禁都需要逃生门，否则真实世界会把门禁撞碎。区别在于逃生门是**有纪律的例外**，还是**默认出口**。

### 1. 行内豁免的最低纪律

ESLint 的豁免注释必须带**理由**，没有理由的豁免一律打回：

```ts
// 好的豁免：范围最小 + 有理由 + 可追踪
// eslint-disable-next-line no-console -- 调试用日志，随 #1421 移除
console.log(payload);

// 坏的豁免：整文件禁用、无理由、无期限
/* eslint-disable no-console */
```

三条硬规则，写进共享配置包的 README（规范本身也要有规范）：

- **范围最小化**：`eslint-disable-next-line` > 单条规则的块级 disable > 多规则整文件 disable。整文件 disable 必须在评审里单独说明
- **理由必填**：`--` 后面写清"为什么这里可以豁免"。这是给半年后读到这行的人看的，也是给评审者看的
- **要能被统计**：CI 定期跑一行统计，豁免数量进度量（下一节），只增不减的豁免数是规则设计失败的红灯

### 2. 规则级豁免：用 overrides，别用散落的注释

如果某类目录确实需要不同的规则（生成代码、测试文件、脚本），在 flat config 里**集中声明**，而不是让业务代码里散落几十处 disable：

```js
{
  files: ['**/generated/**'],
  rules: { /* 生成代码不做任何检查 */ 'no-unused-vars': 'off' },
},
{
  files: ['**/*.{test,spec}.*'],
  rules: { '@typescript-eslint/no-explicit-any': 'off' }, // 测试里放宽
},
```

集中声明的好处是**可审计**：打开配置文件就知道整个仓库有哪几类"合法豁免区"，各自为什么存在。散落的 disable 做不到这一点。

## 八、门禁分级与度量

### 1. 一张分级表定全部执法点

落地时最常见的混乱是"什么东西在哪拦"没定清楚，结果要么重复拦截惹人烦，要么全靠 CI 事后红。一张表定死：

| 检查项 | 级别 | IDE | pre-commit | CI | 说明 |
| --- | --- | --- | --- | --- | --- |
| 格式（Prettier） | error | format on save | `--write` 自动修 | `--check` 阻断 | 本地自动修，CI 只需校验 |
| 质量（ESLint，非类型） | error | 实时红线 | lint-staged 阻断 | 阻断（diff 模式） | 新代码零容忍 |
| 类型（tsc） | error | 实时红线 | 不放（太慢） | `--noEmit` 全量阻断 | 必须全量，因为契约是全局的 |
| type-aware 规则 | error | 有条件开 | 不放 | 阻断（diff 模式） | 慢，只查变更行 |
| 存量 warning | warn（预算） | 灰色波浪线 | `--max-warnings=0` | 预算检查 | 只减不增 |
| 提交信息 | error | 无 | commit-msg 阻断 | 无 | 本地管就够，CI 不重复 |

注意 tsc 那一行的"不放 pre-commit"：类型检查是全仓语义分析，塞进 hook 会把 commit 拖到分钟级，触发大规模 `--no-verify`。**它的执法点只在 CI**——IDE 的实时红线已经提供了前移的反馈。

### 2. 度量：四个数

| 指标 | 健康值 | 说明 |
| --- | --- | --- |
| pre-commit 耗时 p95 | < 10 秒 | 超过必然出现高频 `--no-verify`，这是最重要的健康指标 |
| 全仓 warning 总数 | 单调下降 | 预算棘轮的直接读数，每次迭代降一档 |
| 豁免注释数量 | 稳定或下降 | 上升说明规则误伤面太大，回去修规则而不是加豁免 |
| CI lint 步耗时 p95 | < 3 分钟 | 用 `--cache` 与 diff 模式压；慢了大家就开始不看 CI 输出 |

其中第一个最容易被忽视：**门禁系统的所有设计，最终都折算成"开发者愿意等多久"这一件事**。hook 超过 15 秒，绕过率会明显上升；绕过的人多了，团队会得出"hook 没用"的错误结论，然后拆掉它。

### 3. 如果只能做三件事

- **第一件（半天）：Prettier + format on save + CI `--check`**。一次性终结全部格式争论，性价比最高、阻力最小
- **第二件（一天）：husky + lint-staged + commitlint，CI 同步跑同一套检查**。新代码零容忍的底线立起来
- **第三件（持续）：老仓库上 warning 预算棘轮，每个迭代降一档**。存量不再是被遗忘的债，而是有偿还计划的债

## 九、反模式清单

| 反模式 | 症状 | 后果 |
| --- | --- | --- |
| `eslint-plugin-prettier` 全量开启 | 格式问题以 lint error 报出，编辑器双重提示 | 两层职责重新搅在一起，lint 变慢 |
| 老仓库一步到位全量 error | CI 上线当天几千个 error | 挂"允许失败"，门禁归零，比不上更糟 |
| pre-commit 跑测试 / build | commit 等三分钟 | 团队学会 `--no-verify`，hook 体系名存实亡 |
| 只有 CI 没有 hook | 一切问题在合并前才暴露 | 反馈周期拉长，"style: format" 提交污染 blame |
| 只有 hook 没有 CI | 本地检查全靠自觉 | 绕过无成本，门禁对"不想遵守的人"无效 |
| 豁免无纪律 | `eslint-disable` 满天飞且无理由 | 规则名存实亡，没人再敢动配置 |
| 规则越多越好 | 上百条 error 规则，多数没人被咬过 | 误报稀释信噪比，开发者学会无条件找豁免 |
| 预算只设不查 | `--max-warnings` 写在文档里 | 存量永远不降，warning 常态化被无视 |

倒数第二条值得展开一句：**每条 error 规则都应该回答"我们被它咬过吗，或者我们确信会被咬吗"**。规则清单是长出来的（每次真实事故后加一条），不是抄来的（把某大厂的开源配置整包搬进来）。抄来的配置里一半规则和你的业务无关，它们唯一的产出是噪音。

## 十、总结

收拢成八句话：

- **格式、质量、类型是三件事**，分别交给 Prettier、ESLint、tsc，每类问题只有一个 owner 和一个执法点。搅在一起的下场是格式争论淹没质量审查
- **`eslint-config-prettier` 是唯一的结合点**，`eslint-plugin-prettier` 不推荐；type-aware lint 用 `projectService`，且只跑在 diff 模式上
- **配置必须是内部包**（`@acme/eslint-config`），规范才有 Single Source，升级才可能"改一处、全仓生效"
- **拦截点四层：IDE → pre-commit → pre-push → CI**。越靠左修复越便宜，但只有 CI 是必然执行——本地门禁的价值在体验，CI 门禁的价值在强制
- **pre-commit 必须秒级**：lint-staged 只查 staged 文件，hook 超过 15 秒，绕过率失控，整个体系失去公信力
- **历史项目用 diff 模式冻结存量、用 warning 预算棘轮还债**：新代码零容忍（`--max-warnings=0`），存量只减不增（预算文件进 git，调高必须评审）
- **豁免要有纪律**：行内豁免必须最小范围 + 必须写理由；目录级豁免用 flat config 集中声明，保持可审计
- **规则是长出来的，不是抄来的**。每条 error 规则都该能回答"我们被它咬过吗"

还有一句观念层面的：**规范系统的产出不是"代码变好看了"，而是"评审的注意力被释放了"**。当缩进、引号、提交信息全部由机器执法，评审会上剩下的四十五分钟才真正用于讨论架构和边界——这才是这套工具链真正的回报。

门禁拦住了不合规的代码，只解决了"合并前"的半程。代码合进主干之后呢？构建、测试、部署谁来串，缓存谁来管，灰度和回滚怎么设计——这就是下一篇《CI/CD 流水线设计——从代码提交到自动上线》要讲的：把本篇的"检查"放进一条完整的流水线，让每次合并都自动走向可发布的产物。

> 核验来源（访问日期：2026-12-09）：[ESLint Flat Config](https://eslint.org/docs/latest/use/configure/flat)、[typescript-eslint Getting Started](https://typescript-eslint.io/getting-started) 与 [projectService 说明](https://typescript-eslint.io/troubleshooting/typing/#projectservice)、[eslint-config-prettier](https://github.com/prettier/eslint-config-prettier)、[Prettier 文档](https://prettier.io/docs/)、[@stylistic/eslint-plugin](https://eslint.style/)、[husky 文档](https://typicode.github.io/husky/)、[lint-staged](https://github.com/lint-staged/lint-staged)、[commitlint](https://commitlint.js.org/)、[eslint-plugin-diff](https://github.com/paleite/eslint-plugin-diff)、[stylelint](https://stylelint.io/)。文中版本基线为 ESLint 10.16、@eslint/js 10.0.1、typescript-eslint 8.75、Prettier 3.10、eslint-config-prettier 10.2、@stylistic 6.1、husky 9.1.7、lint-staged 17.7、@commitlint/cli 21.3、stylelint 18.2、eslint-plugin-diff 2.1.7（查询自 npm registry）；precise-commits 1.0.2 为最后发布版本，自 2019 年起未更新。文中耗时、预算等数字为经验区间，请按团队规模校准。
