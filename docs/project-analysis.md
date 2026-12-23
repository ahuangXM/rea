\---  
title: 项目结构、功能与使用方式分析  
description: REA（Reverse Engineer Anything）全面分析——项目结构、分层架构、功能矩阵、安装与命令行/MCP 用法、开发体系。  
\---

# REA 项目全面分析

> 适用版本：`rea-agents@6.3.0`（仓库 `main`，npm 发布于 2026-10-11）  
> 许可证：MIT ｜ 实现语言：TypeScript（运行时 `dist/`）+ Python/Java/Swift 桥接 + 少量 C++ 原生模块  
> 定位：一个面向逆向工程的 **MCP Server + 统一 CLI**，让编码智能体（Agent）或终端用户在不依赖源码的情况下，对二进制、应用与运行时行为进行本地化调查，并附带可追溯的"证据（Evidence）"。

本文从 **项目结构 → 分层架构 → 核心概念 → 功能矩阵 → 安装与使用 → 开发体系** 六个维度，对 REA 做一次系统性梳理，作为团队上手与二次开发的索引。

---

## 1. 项目概览

| 项                       | 内容                                                                            |
| ------------------------ | ------------------------------------------------------------------------------- |
| 包名 / MCP 名            | `rea-agents` / `io.github.morluto/rea`                                          |
| 入口命令                 | `rea`、`rea-agents`（均指向 `scripts/rea.mjs`）                                 |
| 运行要求                 | Node.js `22.x (>=22.19)`、`24.x (>=24.11)`、`26+`（23/25/预发布不支持）；需 npm |
| 原生分析引擎             | Hopper、Ghidra、IDA（Bring-Your-Own，setup 可经批准安装 Hopper）                |
| 静态分析（无需原生引擎） | JavaScript/Electron、.NET 程序集                                                |
| 分析位置                 | **全部本地**（不向外部上传目标）                                                |
| 文档体系                 | VitePress（`docs/`，`base: /rea/`）                                             |
| 构建/测试编排            | Turbo（`turbo.json`）+ Vitest（`vitest.config.ts`）                             |

核心理念：REA 不止"反编译出代码"，而是返回**带来源（provenance）的证据、推断与未决疑问（unknowns）**，让 Agent 据此解释行为、编写并测试实现。每一条结论都能回溯到具体观察。

---

## 2. 项目结构（目录地图）

```
rea/
├── scripts/                 # CLI 入口与构建/生成/校验脚本（Node/ESM）
│   ├── rea.mjs              # 唯一 bin 入口：分发 mcp / doctor / 各 CLI 子命令
│   ├── generate-mcp-tool-catalog.mjs   # 生成 MCP 工具清单（.cache/mcp-tool-catalog.json）
│   ├── generate-*-metadata.mjs         # 生成 skill / product / completion / error-schema 元信息
│   ├── verify-*.mjs        # 各 provider / 客户端的真实环境校验（ghidra/hopper/ida/android/...）
│   ├── run-exclusive.mjs   # 生成制品的互斥锁，避免并发写 .cache / docs/public
│   └── prepare.mjs / prepack.mjs
├── bridge/                 # 多语言桥接实现（对接外部逆向引擎）
│   ├── hopper_bridge.py            # Hopper（Python GUI 桥）
│   ├── ghidra/ReaGhidra*.java      # Ghidra headless 桥（含 COM/NativeAOT/种子/noreturn 修复）
│   ├── android/ReaJadxBridge.java  # JADX 反编译桥
│   ├── mitmproxy/capture.py        # Web 网络抓包桥
│   ├── pwntools/*.py               # ELF 布局 / 崩溃记录（需 Linux x64）
│   ├── pwndbg/*.py                 # 调试上下文桥
│   ├── native/*.swift / rea_lldb_tracer.py  # Apple 原生 UI / LLDB 追踪
│   └── process/*.swift             # 进程捕获 token 读取（Apple）
├── native/                 # C++ 原生模块（非 TypeScript！）
│   └── windows/           # Windows 权限/授权边界（Job Object、私有运行时 DACL、reparse 安全路径）
│       └── build/rea-windows-x64.node
├── src/                   # TypeScript 主代码（见下一节分层）
├── tests/                 # Vitest 多项目维度测试（见第 6 节）
├── docs/                  # VitePress 文档库（本文件所在处）
│   ├── .vitepress/config.ts
│   ├── index.md / installation.md / cli.md / mcp-contracts.md ...
│   ├── architecture.mermaid   # 架构图（改动组合层时必读）
│   └── public/ / verification/  # 生成产物（product-catalog.json 等，属忽略输出）
├── third_party/           # 第三方组件说明（pwntools / evmole / pwndbg 等的 README 与许可）
├── .agents/skills/reverse-engineer-anything/  # 可编辑的 skill 源（SKILL.md + references）
├── server.json / turbo.json / tsconfig*.json / package.json / AGENTS.md / README*.md
└── install.sh             # curl 安装包装脚本
```

> ⚠️ 易混淆点
>
> - `native/`（C++ 模块）≠ `src/native/`（TS 原生分析适配层），二者职责不同。
> - 仓库**没有** `bridge/ida` 或 `bridge/apktool` 目录：IDA 由 `src/ida` 直接驱动，Apktool 由 `src/apktool` 以子进程调用。
> - `skills/`（根目录）是 `turbo artifacts:skills` 的**生成产物**，已被忽略；可编辑源在 `.agents/skills/`。

---

## 3. 分层架构（依赖向内流动）

REA 严格遵循 **领域语义 → provider 适配层 → 共享应用工作流 → CLI/MCP 适配层** 的四层依赖方向（`AGENTS.md`）。引擎私有协议只停留在最外层，领域/应用层不掺杂具体引擎实现。

### 3.1 `src/` 分层

| 层                   | 目录                                                                                                                                                                                                                             | 职责                                                                                |
| -------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------- |
| **领域语义（最内）** | `src/domain/`、`src/contracts/`                                                                                                                                                                                                  | 证据、结果/错误代数、快照、身份、权限；所有 tool/prompt/session 的 JSON-Schema 契约 |
| **provider 适配层**  | `src/hopper/`、`src/ghidra/`、`src/ida/`、`src/jeb/`、`src/android/`、`src/apktool/`、`src/adb/`、`src/dotnet/`、`src/evm/`、`src/browser/`、`src/javascript/`、`src/inspector/`、`src/windows/`、`src/native/`、`src/firmware/` | 各引擎/平台的 TS 客户端、协议、provider、session、capabilities                      |
| **共享应用工作流**   | `src/application/`、`src/composition/`                                                                                                                                                                                           | 服务编排与端口实现；把 adapter 接线成 service 的工厂（`create*Provider`）           |
| **CLI/MCP 适配层**   | `src/cli.ts` + `src/cli/`、`src/server/`、`src/main/`                                                                                                                                                                            | 命令定义与注册；MCP server 装配；stdio 传输启动                                     |
| **跨层原语**         | `src/process/`、`src/artifacts/`、`src/config/`、`src/filesystem/`、`src/reference/`、`src/evaluation/`                                                                                                                          | 进程监管与身份、快照环境、MCP 资源作用域、配置/文件系统/参考源码/评测               |

### 3.2 统一的"调查/证据"模型

- **`AnalysisProvider`（`src/application/AnalysisProvider.ts`）**：跨引擎的统一分析契约。`AnalysisOperation` 是所有工具名的联合类型；`AnalysisExecution` 是带 provider provenance 的原子观察。CLI 与 MCP 共用 `DirectAnalysis`（`runDirectAnalysis` / `runProviderAnalysis`）。
- **调查账本（`src/application/investigation/`）**：`EvidenceLedger`、`InvestigationRecords`（`recordEvidence` / `readEvidence` / `recordUnknown`）是统一的"证据与未决疑问"记录所有者，独立于具体二进制执行。
- **MCP server 装配链**：`src/main.ts:run()` → `src/main/transport.ts` → `src/main/startup.ts` → `src/server/createServer.ts`（`createServer` → `new EvidenceMcpServer(...)`）。
- **工具注册**：`registerBinaryAnalysisTools`（官方/增强/证据/产物/托管工具）、`registerConfiguredAnalysisTools`（Android/JEB/诊断/EVM/固件/Web/JS 恢复等）、`registerObservationTools`（browser/electron/JS 运行时/应用）、`registerAdbTools`/`registerApktoolTools`/`registerSessionTools`。
- **提示与资源**：`registerGuidedPrompts`（`PROMPT_CONTRACTS`）；MCP 资源作用域 `ArtifactResourceScope`。
- **工具清单生成**：所有契约在 `src/contracts/toolContracts.ts` 的 `TOOL_CONTRACTS` 聚合，由 `scripts/generate-mcp-tool-catalog.mjs` 启动内存 MCP server 收集已注册工具并校验 input/output JSON-Schema（Ajv2020），输出 `.cache/mcp-tool-catalog.json`。人类可读契约见 `docs/mcp-contracts.md`。

### 3.3 贯穿全局的核心概念

| 概念                     | 位置与说明                                                                                                                                                                                      |
| ------------------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **证据 Evidence**        | `src/domain/evidence.ts`（`createEvidence`、`providerSchema`、`subjectSchema`）+ `evidenceBundle.ts` / `evidenceErrors.ts`。每条结论附来源。                                                    |
| **结果/错误代数 Result** | `src/domain/result.ts`（`Result<T,E>`、`ok`/`err`）。错误代数簇：`analysisErrorBase/Core/Projection/Presentation/Cleanup.ts`、`providerAdapterError.ts` 等。                                    |
| **会话 Session**         | `src/domain/analysisSnapshot.ts` + `src/application/binary/BinarySession*`；MCP 侧 `registerSessionTools.ts`、`sessionAvailabilityPolicy.ts`。                                                  |
| **身份 Identity**        | `src/identity.ts`（`PRODUCT_IDENTITY`：统一包名/CLI/MCP/skill 身份，防止注册漂移）、`src/catalogIdentity.ts`、`src/serverIdentity.ts`、进程 `ProcessOwnershipIdentity` 等。                     |
| **权限 Authority**       | `src/process/WindowsAuthority.ts`（Windows 原生权限集）；`src/application/ReconstructionObligationAuthority.ts`（重建义务证明校验）。Ghidra/IDA 的 mutation 权限受严格约束（Windows P0 只读）。 |
| **快照 Snapshot**        | `src/domain/analysisSnapshot.ts`、`src/process/snapshotEnvironment.ts`、`src/process/capture/FilesystemSnapshot.ts`；provider 侧 `GhidraTargetSnapshot.ts` 等。                                 |

---

## 4. 功能矩阵（可分析目标）

下表汇总 REA 支持的分析目标、返回内容与前置要求（依据 `README.md` 与 `docs/` 各指南）：

| 目标                      | REA 返回                                           | 要求与指南                                                                                                  |
| ------------------------- | -------------------------------------------------- | ----------------------------------------------------------------------------------------------------------- |
| 原生二进制（Native）      | 伪代码、汇编、字符串、符号、调用与引用             | Hopper / Ghidra / IDA；[native analysis](./native-investigation)                                            |
| 离线 ELF 布局             | 段/节、原始符号/重定位、静态缓解候选               | 调用方自备 pwntools（Linux x64）；[binary diagnostics](./binary-diagnostics)                                |
| EVM 字节码                | 分发选择器、字节偏移、推断参数与可变性             | 本地 raw/hex（Linux x64）；[EVM guide](./evm-bytecode)                                                      |
| 录制的 Linux 崩溃         | 原始笔记、各线程寄存器/信号、可选映射候选          | 调用方自备 pwntools / 可选 GDB·pwndbg；[recorded crashes](./recorded-crashes)                               |
| JavaScript / Electron     | 模块、导入、source map、路由、IPC、原生插件关系    | Node.js + npm（无需原生引擎）；[app analysis](./javascript-artifact-reconstruction)                         |
| 网站                      | 页面结构、脚本、网络观测、截图                     | Chrome 系浏览器；[browser analysis](./browser-observation)                                                  |
| 网络抓包（HAR/mitmproxy） | 请求、响应、暴露的载荷、来源位置                   | HAR；Linux 上 mitmdump；[capture guide](./web-network-captures)                                             |
| .NET 程序集               | 元数据、CIL 指令、声明的原生依赖、构建比对         | 无（仅静态）；[managed-code guide](./managed-code-analysis)                                                 |
| Android APK               | Manifest、类、反编译方法、引用                     | Headless JADX + 完整 JDK（x64）；[Android guide](./android-analysis)                                        |
| Android 设备              | 设备/包/进程/日志/转储/截图、APK 传输              | 调用方自备 adb；[ADB guide](./adb-device-analysis)                                                          |
| JEB 项目                  | 引擎支撑的单元、产物摘要、类型/方法伪代码          | 调用方启动的 JEB MCP（`REA_JEB_MCP_URL`）；[JEB guide](./jeb-analysis)                                      |
| Android 资源              | 解码 Manifest、字符串表、区域、版本事实            | 调用方自备 Apktool；[resource guide](./apktool-resource-analysis)                                           |
| 固件                      | 区域、提取结果、原生分析交接                       | Binwalk/Unblob（Linux）；[firmware guide](./firmware-analysis)                                              |
| 包与资源                  | 文件清单、摘要、plist、Apple bundle 解剖、提取资源 | [artifact reconstruction](./javascript-artifact-reconstruction)、[Apple apps](./apple-application-analysis) |
| 进程行为                  | 终端输出、交互、退出与文件系统观测、运行比对       | Linux/macOS 原生 PTY；[process capture](./process-capture)                                                  |

> 静态 JS 与 .NET 检查**不运行**目标应用；运行时捕获（浏览器/Electron/进程/ADB）会在你的用户权限下运行或交互目标，各指南说明其副作用。

---

## 5. 安装与使用

### 5.1 安装与注册到智能体

```bash
# 引导式安装：选择 agent、审阅变更、批准（会注册 MCP 并安装匹配的 skill）
npx rea-agents setup
npx rea-agents@latest setup      # 明确拉取最新发布版本

# 仅安装 CLI 命令到 PATH
npm install --global rea-agents
rea --help

# 仅安装 skill（不带 MCP 注册）
npx skills add morluto/rea --skill reverse-engineer-anything

# 通过官方 MCP Registry 发现：io.github.morluto/rea
```

`setup` 支持 `--client`（如 `claude_code`/`cursor`/`codex`/`gemini_cli`/`windsurf`/`vscode`/`grok_build`/`hermes` 等十余种）、`--all-detected`、`--skill=false`、`--dry-run`、`--yes`、`--install-hopper`。**所有变更在写文件或安装 Hopper 前需显式批准**，且保留原有配置备份。

支持的 agents（节选，`--client` 值）：Claude Code、Claude Desktop、Codex、Cursor、Gemini CLI、Windsurf、Devin、OpenCode、Antigravity、GitHub Copilot CLI、Command Code、Qwen Code、VS Code、Grok Build、OMP、Pi、Hermes。

### 5.2 命令行（CLI）用法

CLI 与 MCP server 共用同一套应用工作流与证据契约。每次 CLI 调用是独立进程，需用 `--snapshot`/`--json` 保存结果以便后续复用。

**静态 JavaScript / Electron（无需原生引擎）：**

```bash
npx -y rea-agents@latest analyze-javascript-application /absolute/path/to/app --json
# 导出后做视图投影（完整 Evidence 可达数百 MB，投影摘要仅约 10KB）
rea analyze-javascript-application /path/app --json > app-evidence.json
jq -c '{source:{kind:"inline",evidence:.},view:{kind:"summary"}}' app-evidence.json > app-view.json
rea inspect-analysis-view app-view.json
```

**原生分析（需先配置 Hopper/Ghidra/IDA）：**

```bash
rea analyze  /path/program --provider ghidra --json
rea search  /path/program "search" --provider ghidra --json
rea function /path/program main --provider ghidra --json
rea decompile /path/program 0x1000 --provider ghidra --json
rea xrefs   /path/program 0x1000 --provider ghidra --json
rea trace   /path/program "search" --provider ghidra --json
rea instructions /path/program 0x1000 --provider ghidra --json
```

`analyze`/`inspect` 共享原生概览；`function` 返回函数档案；`decompile` 返回伪代码；`instructions` 仅汇编。macOS `.app` bundle 可直接传入。

### 5.3 选择 provider 与诊断

```bash
rea providers --json        # 列出可用 provider 及其支持的操作
rea capabilities --json      # 列出辅助能力
rea doctor --json            # 只读诊断：审计所有注册、skill、引擎
rea doctor --provider ghidra --json   # 仅诊断某个引擎
rea doctor --client codex --json      # 仅诊断某个 agent 注册
rea doctor --skill --json            # 仅诊断已安装的工作流指令
```

- 自动选择：当仅有一个 provider 支持目标时自动使用；多个支持时需显式 `--provider`（或环境变量 `REA_ANALYSIS_PROVIDER`，或在 MCP `open_binary` 传 `provider_id`）。
- `ambiguous` 错误 → 从 `details.candidate_ids` 选一个；`provider_unavailable` → 运行 `rea doctor --provider ID --json` 诊断引擎。

### 5.4 快照、证据导入导出、版本比对

```bash
# 快照：目标字节/操作/参数/provider/设置完全一致时复用结果（本地、仅属主权限）
rea analyze /path/program --provider ghidra --snapshot /path/analysis/program.json
# 再次执行相同查询即命中缓存；MCP 侧 open_binary 接受 snapshot_path，close_binary 接受 snapshot_path+overwrite

# 证据导入/导出/比对（保留产物身份、来源、观察、推断与未决项）
rea evidence-import /path/evidence/bundle.json
rea evidence-export /path/evidence/bundle.json /path/evidence/canonical.json
rea compare /path/left.json /path/right.json

# 导入历史源码做"源码→产物"比对（记录哈希与排除模式；Windows 原生返回 unsupported_host）
rea import-reference-source /absolute/path/to/source
```

### 5.5 手动 MCP 注册（不使用 setup）

```json
{
  "mcpServers": {
    "rea": {
      "command": "npx",
      "args": ["-y", "rea-agents@6.3.0", "mcp"]
    }
  }
}
```

持久注册应锁定**具体版本**；`rea setup` 写入同样的 package-runner 形态并钉到执行 setup 的精确版本。运行 `rea mcp` 即以 stdio 启动 server。

### 5.6 输出与退出状态

- 默认终端格式为 TOON；`--json` 在终端缩进、管道/重定向时紧凑（利于 Agent 与脚本；用 `jq .` 美化）。
- 退出码：`0` 操作完成（结果可能含部分证据/警告/未决项）；`1` 无法完成（结构化输出指出无效输入/权限/取消/超时等）；`128+N` 信号 N 结束进程。
- `setup --dry-run` 返回 `planned` 并退出 `0`；已取消的 setup 也退出 `0`；`setup` 在 `needs_confirmation`/`needs_human` 时退出 `1`。
- 建议在支持 shell 启用 `pipefail`，使下游格式化器保留 REA 的失败状态。

### 5.7 更新与卸载

```bash
rea update                 # 仅更新拥有当前 CLI 的 npm 安装；不重开引导
rea uninstall              # 仅移除 REA 拥有的 agent 注册与 skill
rea uninstall --purge-data # 额外清除 ~/.rea 下缓存与状态
```

卸载**保留** Hopper、Node.js、Evidence 文件、捕获物、无关 skill 与其他 MCP server。

---

## 6. 开发体系（构建 / 测试 / 质量门禁）

### 6.1 构建

- `tsconfig.json`：含 `src/**`、`tests/**`、`vitest.config.ts`、`docs/.vitepress/config.ts`（用于 typecheck）。
- `tsconfig.build.json`：`extends` 前者，`rootDir: "src"`，仅编译运行时 `src`，排除测试/文档；输出到 `dist/`。
- `compile` = `tsc -p tsconfig.build.json`；`build` = `turbo run artifacts:skills --force`（连带 compile 与生成 skills）。
- Windows 原生模块：`build:windows-native`（`scripts/build-windows-native.mjs`）→ `native/windows/build/rea-windows-x64.node`。

### 6.2 测试（Vitest 多项目）

`vitest.config.ts` 的 `TEST_PROJECTS` 覆盖：`domain`、`services`、`adapters`、`composition`、`boundary`、`process-boundary`、`mcp-boundary`、`process-global`、`acceptance`、`conformance`、`evaluation`。`tests/` 按维度组织（`acceptance/`、`boundary/`、`composition/`、`conformance/`、`evaluation/`、`fixtures/`、`support/`），覆盖率阈值要求 `src/domain ≥80%`、`src/contracts ≥85%`。

常用命令：`test:fast`（核心项目）、`test:changed`、`test:coverage`、`test:ci`（含 junit 报告）。

### 6.3 质量门禁（CI/PR）

| 命令       | 范围                                                                                                                                                                                                                                               |
| ---------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `check`    | `turbo run typecheck lint format:check knip metadata:check` + `verify:architecture-guards`                                                                                                                                                         |
| `check:pr` | `check` 全部 + `test:run` + `docs:check` + `jscpd` + `scan:todos`                                                                                                                                                                                  |
| 单项       | `typecheck`(tsc)、`lint`(oxlint + verify:module-boundaries)、`format:check`(oxfmt)、`knip`、`metadata:check`、`mcp-catalog:check`、`docs:check`、`jscpd`(src/tests 重复率)、`scan:todos`、`verify:architecture-guards`、`verify:module-boundaries` |

`turbo.json` 定义上述任务的 `dependsOn`/`inputs`/`outputs` 以实现内容哈希缓存（如 `artifacts:mcp-catalog` 产出 `.cache/mcp-tool-catalog.json`，`artifacts:skills` 产出 `skills/**`）。

### 6.4 生成产物（属忽略输出，勿手改源之外）

- `docs/public/product-catalog.json`（来自 `generate-product-catalog.mjs`）
- `docs/verification/managed-conformance-*.json`（来自 `generate-completion-ledger.mjs`）
- `docs/error-contract.schema.json`（来自 `generate-error-schema.mjs`）
- `.cache/mcp-tool-catalog.json`（来自 `generate-mcp-tool-catalog.mjs`）

> 改动契约/技能时：编辑 `src/contracts/*` 与 `.agents/skills/reverse-engineer-anything/`，再运行对应 `generate-*` / `artifacts:*` 重新生成，不要手改上述产物。

---

## 7. 文档与资源导航

| 资源                      | 路径 / 链接                                                                                                              |
| ------------------------- | ------------------------------------------------------------------------------------------------------------------------ |
| 安装与 setup              | [installation.md](./installation)                                                                                        |
| CLI 与证据                | [cli.md](./cli)                                                                                                          |
| Agent 提示（引导式调查）  | [mcp-prompts.md](./mcp-prompts)                                                                                          |
| MCP 契约（工具结果/会话） | [mcp-contracts.md](./mcp-contracts)                                                                                      |
| 工具设计原则              | [tool-design.md](./tool-design)                                                                                          |
| 架构图                    | `docs/architecture.mermaid`                                                                                              |
| 各调查/provider 指南      | `docs/` 下 `native-investigation`、`javascript-*`、`browser-*`、`android-*`、`ghidra-*`、`ida-provider`、`firmware-*` 等 |
| 官网（带插图指南与案例）  | <https://rea.tools/>                                                                                                     |
| 源码仓库                  | <https://github.com/morluto/rea>                                                                                         |
| 社区                      | Discord · GitHub Issues/PRs                                                                                              |

---

## 8. 小结

REA 是一个**以"证据可追溯"为核心、单一 MCP+CLI 形态**的本地逆向工程平台：

1. **结构清晰、分层严格**——领域契约在内、provider 适配居中、应用工作流与 CLI/MCP 在外；引擎私有协议不污染领域层。
2. **能力覆盖广**——从原生二进制（Hopper/Ghidra/IDA）、JS/Electron、.NET、Android、Web、固件到 EVM、进程与 ADB，统一以 Evidence/Session/Identity/Authority 模型贯穿。
3. **使用门槛分层**——静态 JS/.NET 开箱即用；原生分析按需 Bring-Your-Own 引擎；`setup` 引导式注册、`doctor` 只读诊断、`--json`+快照支撑脚本与 Agent 流水线。
4. **工程化成熟**——Turbo 缓存、Vitest 多项目、严格 typecheck/lint/knip/jscpd/架构守卫与文档校验，契约与 skill 由脚本生成而非手改。

团队上手建议路径：先 `npx rea-agents setup` 注册到常用 Agent → 用 `analyze-javascript-application` 跑通静态分析建立信心 → 配置 Ghidra/Hopper 后做原生调查 → 需要二次开发时从 `src/domain` 与 `src/contracts` 入手、遵循分层方向、靠 `check:pr` 门禁保质量。
