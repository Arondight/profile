# Oh My OpenAgent（OmO）配置说明

本目录提供 Oh My OpenAgent（OmO）的配置文件与使用说明，示例环境为阿里云百炼 Token Plan。

- 配置文件：[omo.jsonc](omo.jsonc)，对应 `~/.omo/omo.jsonc`；[agent/settings.json](agent/settings.json) 与 [agent/keybindings.json](agent/keybindings.json)，对应 `~/.omo/agent/`
- 引擎设置与按键：界面选项与按键同步自 [pi](../pi/README.md)——默认模型 `kimi-k3.1-pro`（思考 `max`），`Enter` / `Shift+Enter` / `Ctrl+J` 换行，`Ctrl+Enter` / `Alt+S` 提交；工具集沿用 OmO 默认（不复制 pi 的 `defaultTools`）
- 覆盖形态：OmO Native（独立 `omo` 命令）与 OpenCode 插件（Ultimate）
- 示例环境：OmO Native 5.1.189（senpi 2026.12.23-7）、OpenCode 插件 5.1.189、OpenCode 1.19.6

> **时效性**：agent、category 与模型清单会随 [Oh My OpenAgent](https://github.com/code-yeongyu/oh-my-openagent) 及各提供商更新。本文涉及版本与模型的描述均基于上述环境，使用前以 `omo doctor`、`omo --list-models`、`opencode models` 及最新 [JSON Schema](https://raw.githubusercontent.com/code-yeongyu/oh-my-openagent/dev/assets/omo.schema.json) 为准。

---

## 1. 配置概览

### 1.1 模型分配

本配置按角色能力需求划分四个模型档，两个形态使用同一分配思路。

| 档位                | 模型（Token Plan）         | 思考强度 | 承担角色                         |
| ------------------- | -------------------------- | -------- | -------------------------------- |
| 主 agent / 旗舰     | `kimi-k3.1-pro`            | `max`    | 主编排、规划、设计、创意、写作   |
| 独立评审 / 深度推理 | `glm-5.4`                  | `max`    | 计划评审、顾问评审、深度推理通道 |
| 视觉与多模态        | `qwen4-max`                | `xhigh`  | 深度执行通道、多模态分析         |
| 快速检索            | `deepseek-v4.1-flash-1214` | `max`    | 代码检索、文档检索、琐碎改动     |

具体到各形态：

**OmO Native**（provider `qwen-token-plan-cn`）

| 模型                       | 覆盖角色                                                                                              |
| -------------------------- | ----------------------------------------------------------------------------------------------------- |
| `kimi-k3.1-pro`            | 主 agent（`model_profile`）、`plan-consultant`、`architect`、`visual-engineering`、`unspecified-high` |
| `glm-5.4`                  | `plan-reviewer`                                                                                       |
| `qwen4-max`                | `deep`（含多模态）                                                                                    |
| `deepseek-v4.1-flash-1214` | `explore`、`quick`、`unspecified-low`                                                                 |

**OpenCode 插件**（provider `alibaba-token-plan-cn`）

| 模型                       | 覆盖角色                                                                                                |
| -------------------------- | ------------------------------------------------------------------------------------------------------- |
| `kimi-k3.1-pro` (max)      | `sisyphus`、`prometheus`、`metis`、`atlas`、`sisyphus-junior`、`visual-engineering`、`unspecified-high` |
| `glm-5.4`                  | `oracle`、`momus`                                                                                       |
| `qwen4-max`                | `deep`、`multimodal-looker`                                                                             |
| `deepseek-v4.1-flash-1214` | `explore`、`quick`、`unspecified-low`                                                                   |
| —                          | `hephaestus` 仅接受 GPT 模型，本配置设为 `disable: true`                                                |

### 1.2 使用本配置的前提

- **本配置基于 5.1.189（最低需要 5.1.168）。** 5.1.108 将 `deep-low` / `deep-high` 合并为 `deep`；5.1.168 将 `artistry` / `git` / `writing` / `ultrabrain` 分别归并到 `visual-engineering` / `quick` / `unspecified-low` / `deep`，并移除 `librarian` 内置 agent（改用 `explore`）。更早版本仍使用旧分类与 agent 名称，与本配置和本文描述不一致，需先升级。
- **主模型 `kimi-k3.1-pro` 不在内置 lane 的 provider 白名单内。** 内置 lane 的 Kimi 档只在 `kimi-coding`、`kimi-for-coding`、`moonshotai`、`opencode-go` 上解析，不含 `qwen-token-plan-cn`。因此本配置通过自定义 `model_profiles` 显式指定主模型，不能仅依赖 `daily-normal`。
- **交互式 TUI 不读取 `model_profile`。** TUI 启动模型来自 `~/.omo/agent/settings.jsonc`（或 `settings.json`）的 `defaultProvider` / `defaultModel`，需单独设置为 K3.1 Pro。
- **OpenCode 侧存在两层缓存。** `opencode models` 的模型清单缓存需用 `opencode models --refresh` 刷新；插件本身需 5.1.168+（5.1.47 起提供 K3.1 Pro 的 Sisyphus 系提示，5.1.52 起成为默认 Kimi 模型，5.1.108 合并 `deep`，5.1.168 退役旧 category 与 `librarian`），当前示例使用 5.1.189。
- **GLM 委派角色使用 `glm-5.4`。** 支持图片输入与 1M 上下文；当前无专用 prompt preset（见 [4.4](#44-glm-模型)）。

### 1.3 目录

- [1. 配置概览](#1-配置概览)
- [2. 安装与升级](#2-安装与升级)
- [3. 配置文件机制](#3-配置文件机制)
- [4. 模型选型与角色映射](#4-模型选型与角色映射)
  - [4.1 内置 lane 与主模型](#41-内置-lane-与主模型)
  - [4.2 Native 委派角色](#42-native-委派角色)
  - [4.3 OpenCode 委派角色](#43-opencode-委派角色)
  - [4.4 GLM 模型](#44-glm-模型)
  - [4.5 多模态](#45-多模态)
- [5. 字段参考](#5-字段参考)
- [6. 验证与排障](#6-验证与排障)
- [附录 A Token Plan 模型速查](#附录-a-token-plan-模型速查)
- [附录 B 参考资料](#附录-b-参考资料)

---

## 2. 安装与升级

### 2.1 形态选择

| 形态                          | 宿主                  | 安装方式                       | 适用场景                          |
| ----------------------------- | --------------------- | ------------------------------ | --------------------------------- |
| **OmO Native**                | 无（自带 senpi 引擎） | `omo-ai` npm 包或官方安装脚本  | 需要独立 `omo` 命令，减少宿主依赖 |
| **OpenCode 插件（Ultimate）** | OpenCode 1.4+ / 2     | `bunx oh-my-openagent install` | 已使用 OpenCode，需要完整插件功能 |
| **Codex 插件（Light）**       | Codex CLI             | `npx lazycodex-ai install`     | 已使用 Codex CLI；本文不展开      |

Native 运行在 senpi 引擎上（[pi](https://github.com/badlogic/pi-mono) 的 fork），CLI、会话与扩展机制与 pi 同源。OpenCode 插件仍在维护，但官方文档当前以 Native 为主体，插件专属配置归入 legacy 页面。

依赖要求：

| 依赖                 | 要求         | 说明                                                                                         |
| -------------------- | ------------ | -------------------------------------------------------------------------------------------- |
| OmO Native（二进制） | —            | 官方安装脚本提供自包含二进制，运行时不需要 Node.js、npm 或 Bun                               |
| Node.js              | 24 或更高    | 仅在用 npm / bun 安装 `omo-ai` 时需要；引擎版本由包锁定                                      |
| Bun                  | 1.4 或更高   | Native 可选（`bun add -g --trust omo-ai`）；OpenCode 插件安装器需要 Bun（通过 `bunx` 调用）  |
| OpenCode             | 1.4.0 或更高 | 仅 OpenCode 插件需要；5.1.x 也可加载到 OpenCode 2，启动时提示迁移到 Native                   |
| 网络                 | —            | 安装脚本与 `omo update` 需要访问 `get.omo.dev` / npm；脚本遵循 `https_proxy` / `HTTPS_PROXY` |

示例 provider（两个形态命名不同，指向同一端点）：

| 类别                  | OmO Native provider  | OpenCode provider       |
| --------------------- | -------------------- | ----------------------- |
| 阿里云百炼 Token Plan | `qwen-token-plan-cn` | `alibaba-token-plan-cn` |

### 2.2 安装 OmO Native

```bash
# 官方自包含安装脚本（不需要 Node / Bun）
curl -fsSL https://get.omo.dev/install.sh | bash
# 或用 Bun 包管理器安装（Bun 1.4+）
bun add -g --trust omo-ai
# 或用 NPM 包管理器安装（Node 24+）
npm i -g omo-ai

omo                                     # 启动
omo setup                               # 可选：从 OpenCode 等导入 provider、MCP、skills、模型选择
omo doctor                              # 检查 provider、config、category 与运行环境
omo update                              # 包管理器安装：原地升级；二进制安装需重新执行安装脚本
omo --list-models qwen-token-plan-cn    # 查看模型、上下文、输出与图片能力
```

要点：

- npm 包名为 `omo-ai`，命令名为 `omo`；npm 上的 `omo` 包与本项目无关。
- npm 上的 `omo-ai` 可能滞后于 GitHub 发布。本配置要求 OmO Native ≥ 5.1.168（示例 5.1.189）；若 `omo --version` 低于该版本，请优先使用官方安装脚本或指定版本（例如 `curl -fsSL https://get.omo.dev/install.sh | bash -s -- 5.1.189`）。
- 用 Bun 安装时应带 `--trust`，否则 lifecycle script 可能被拦截。
- 引擎状态在 `~/.omo/agent/`：`auth.json`、`models.json`、`models-store.json` 等使用固定 `.json` 文件名；设置优先读 `settings.jsonc`，没有时读 `settings.json`。
- 5.1.160 起可用 `OMO_HOME`（或 `omo --omo-home <dir>`）重定位整个 OmO 主目录，配置、agent dir、runtime 与缓存等都会放到该目录下，`HOME` 本身不变。
- 二进制默认装到 `~/.local/bin/omo`。若 `omo --version` 不是刚装的版本，用 `command -v omo` 检查 PATH 上是否有旧 `omo`；`omo doctor` 会提示冲突。
- 订阅登录在会话内执行：`/login <provider>`。
- 卸载：二进制安装删除 `~/.local/bin/omo`、`~/.omo/binary-runtime` 与 `~/.omo/install.json`；npm / bun 安装用 `npm uninstall -g omo-ai` 或 `bun remove -g omo-ai`（Bun 可能残留 `~/.bun/bin/omo` shim，可手动删除）。

### 2.3 安装 OpenCode 插件

**方式一：官方安装器（推荐）**

```bash
bunx oh-my-openagent install
```

安装器通过 TUI 完成 provider 检测、模型选择与认证配置。`prepare` 脚本依赖 Bun，因此始终通过 `bunx` 调用。

**方式二：写入 OpenCode 的 `plugin` 数组**

```jsonc
// ~/.config/opencode/opencode.jsonc
// 仅示意 plugin 字段；文件中可能包含 provider、mcp 等配置，应保留。
{
  "plugin": ["oh-my-openagent@latest"],
}
```

使用 TUI 时还需要 `~/.config/opencode/tui.json`：

```jsonc
{
  "plugin": ["oh-my-openagent@latest"],
}
```

官方安装器写入不带 tag 的 `"oh-my-openagent"`，本配置示例用 `@latest`；`tui.json` 的 `plugin` 数组仅需包含该项，其他已有配置应保留。该方式只完成插件加载，provider 认证与模型配置仍需另行完成。

> **官方不支持全局安装插件**：`npm install -g oh-my-openagent`、`bun add -g oh-my-openagent` 均不受支持。插件必须从 OpenCode 加载插件的位置解析；安装器始终用 `bunx oh-my-openagent install`。

### 2.4 更新 OpenCode 插件缓存

OpenCode 会把插件缓存到 `~/.cache/opencode/packages/`。若 `bunx oh-my-openagent doctor` 提示 `Loaded plugin is outdated`，或 `Plugin loaded` 低于 5.1.189，执行：

```bash
cd ~/.cache/opencode/packages/oh-my-openagent@latest
bun add oh-my-openagent@latest

# 若 Bun 提示 postinstall 被拦截
bun pm untrusted
bun pm trust oh-my-openagent   # 仅信任 OMO 相关包
```

也可删除 `~/.cache/opencode/packages/oh-my-openagent@latest` 后重启，或重新执行 `bunx oh-my-openagent install`。

### 2.5 刷新 OpenCode 模型清单

`opencode models` 有独立缓存。Token Plan 上架新模型后执行：

```bash
opencode models --refresh
opencode models alibaba-token-plan-cn
```

否则 `alibaba-token-plan-cn/kimi-k3.1-pro`、`alibaba-token-plan-cn/deepseek-v4.1-flash-1214` 等新条目可能不出现，配置会被判为不可用。

### 2.6 两种形态共存

- 两种形态互不依赖，可同时安装。
- 二者共享 `~/.omo/omo.jsonc`：多数顶层键对两者生效；`model_profile` / `model_profiles` / `memory` / `git_master` / `side_panel` 等只由 Native 读取，`[native]` / `[opencode]` / `[codex]` 各归其形态。
- 两套 category 集合除 Native 多一个 `architect` 外一致（Native 6 个、OpenCode 5 个）。Token Plan 的 `kimi-k3.1-pro`、`glm-5.4`、`qwen4-max` 与 `deepseek-v4.1-flash-1214` 两个形态均已提供，但模型清单不完全相同（当前 Native 25 条、OpenCode 31 条），以各自命令输出为准。
- `omo setup` 可把 OpenCode 的 API key、自定义 provider、MCP 服务器与全局 skills 导入 `~/.omo/agent/`，并把默认模型与 categories / agents 写入 `[native]` 块；已存在的 Native 配置不会被覆盖。OAuth 登录无法复制，需在 omo 内 `/login <provider>`。
- OpenCode 的 `hephaestus` 只接受 GPT 模型（`no-hephaestus-non-gpt` hook）。没有 GPT provider 时不应为其配置 GLM / Kimi；本配置将其设为 `disable: true`。

> **共存提示**：同时安装两种形态时，Native 首次启动可能显示 `OpenCode edition model settings Native does not use`，并列出 `sisyphus`、`hephaestus`、`oracle`、`prometheus`、`atlas`、`sisyphus-junior`、`multimodal-looker` 等 OpenCode 专属 agent。这是预期提示：Native 没有这些 agent，只有 `explore`、`plan-consultant`、`plan-reviewer` 和三个 `omo-native-*` 评审 agent。提示写入 `_migrations` 的 `2026-09-opencode-routing-notice` 后通常仅出现一次；`omo doctor` 在差距存在时会继续列出。复制本配置示例会暂时缺少 `_migrations` 标记，下次启动可能再次提示。仅使用 Native 时，可移除 `[opencode]` 块与 OpenCode 插件入口；两者同时使用时无需处理。

### 2.7 升级检查清单

1. `omo update`（二进制安装则重新执行官方脚本），确认 `omo --version` 不低于 5.1.168（示例 5.1.189），再执行 `omo doctor` 确认 provider 与 category 可用。
2. 把 [omo.jsonc](omo.jsonc) 复制到 `~/.omo/omo.jsonc`，或手动合并 `[native]` / `[opencode]` 块。
3. 把 [agent/settings.json](agent/settings.json) 与 [agent/keybindings.json](agent/keybindings.json) 复制到 `~/.omo/agent/`（引擎设置优先读 `settings.jsonc`，没有时读 `settings.json`；若已有 `settings.jsonc`，需将设置合并进去，否则 `settings.json` 不会生效）。其中默认模型为 `qwen-token-plan-cn` / `kimi-k3.1-pro`，思考强度 `max`，并包含同步自 pi 的界面选项与按键。
4. 执行 `opencode models --refresh`；重启 OpenCode，并确认插件缓存到 5.1.189。
5. 验证：

   ```bash
   omo --print-prompt-sizes -p hi   # 主模型 prompt source 应为 prompt-preset:kimi-k3-1
   opencode models alibaba-token-plan-cn | grep kimi-k3.1-pro
   ```

---

## 3. 配置文件机制

### 3.1 文件位置与优先级

| 层级   | 路径                                     | 优先级 | 说明                                                                                                       |
| ------ | ---------------------------------------- | ------ | ---------------------------------------------------------------------------------------------------------- |
| 用户级 | `~/.omo/omo.jsonc`                       | 低     | 全局配置；也接受 `omo.json`                                                                                |
| 项目级 | `<项目>/.omo/omo.jsonc`（或 `omo.json`） | 高     | 从工作目录向上逐层合并到 `$HOME`（`$HOME` 本身跳过），越近优先级越高；符号链接的项目 `.omo` / 配置会被跳过 |

加载器会把无法解析的文件、未知键和错误值记为 diagnostic 后跳过，不会因单个无效值丢弃整份配置；`omo doctor` 会逐条列出。

> 5.1.160 起，设置 `OMO_HOME=<dir>` 或使用 `omo --omo-home <dir>` 会把整个用户级 OmO 根目录从 `~/.omo` 重定位到该目录（配置、agent dir、runtime、memory、缓存等随之移动），`HOME` 不变；否则仍使用 `~/.omo`。

```jsonc
{
  "$schema": "https://raw.githubusercontent.com/code-yeongyu/oh-my-openagent/dev/assets/omo.schema.json",
}
```

相关文件：

| 文件                                                | 说明                                     |
| --------------------------------------------------- | ---------------------------------------- |
| `~/.omo/omo.jsonc`；`<项目>/.omo/omo.jsonc`         | OmO 配置                                 |
| `~/.omo/agent/settings.jsonc`（或 `settings.json`） | 引擎设置；TUI 的 `Ctrl+S` 写入当前设置源 |
| `~/.omo/agent/keybindings.json`                     | TUI 与应用的按键绑定                     |
| `~/.config/opencode/opencode.jsonc`                 | OpenCode 主配置                          |
| `~/.config/opencode/tui.json`                       | OpenCode TUI 配置                        |

`auth.json`、`models.json`、`models-store.json` 使用固定 `.json` 文件名；引擎设置优先读 `settings.jsonc`。OpenCode / 插件当前使用 `tui.json`；若配置目录中仍有 `tui.jsonc`，以 OpenCode 实际读取的文件为准。

本目录的 `agent/settings.json` 与 `agent/keybindings.json` 可直接复制到 `~/.omo/agent/`，对应 [pi](../pi/README.md) 的同名配置：默认模型保留 OmO 的 `kimi-k3.1-pro`（思考 `max`）；pi 的 `notices.*` 在 OmO/senpi 引擎中由单一的 `showCacheMissNotices: true` 控制；不包含 pi 专用的 `$schema` 与 `lastChangelogVersion`（后者由 OmO 写入 `state.json`）。`defaultTools` 也未复制：OmO Native 的 `defaultTools` 还充当内置扩展工具白名单，pi 的 `codemode` 在 OmO 中名为 `eval`，直接照搬会禁用 `eval`、隐藏 `todo` / `ask_user_question` 等内置扩展工具，并把仅限 eval 的工具展开为直接工具；不设置该项即使用 OmO 默认工具集。

### 3.2 解析顺序与配置块

合并完成后，每个 harness 按以下顺序解析自己的视图，后者覆盖前者，默认值最后补齐：

1. 顶层键（除 `profiles` 与 harness 块外的共享键）
2. 当前 harness 的配置块：`[native]`、`[opencode]` 或 `[codex]`
3. `profiles.<name>`
4. `profiles.<name>` 内的 harness 块

> 层级合并（项目级覆盖用户级）先完成，再应用上述解析顺序；激活的 profile 会覆盖合并后的基础值，与文件层级无关。激活来源优先级为 `OMO_PROFILE`、`OCX_PROFILE`、尾部为 `profiles/<name>` 的 `OPENCODE_CONFIG_DIR`，一次只激活一个。

| 键                | 作用域           | 说明                                                                                                |
| ----------------- | ---------------- | --------------------------------------------------------------------------------------------------- |
| 顶层键            | 多数形态         | `agents`、`categories`、`models`、`task`、`teams`、`disabled_skills` 等共享键；少数键仅 Native 读取 |
| `[native]`        | OmO Native       | Native 专属视图；类型化块，接受与顶层相同的共享键；旧拼写 `[senpi]` 仍兼容                          |
| `[opencode]`      | OpenCode 插件    | 插件专属配置，含 agents / categories / hooks 等；freeform 块，由插件 schema 校验                    |
| `[codex]`         | Codex 插件       | Codex 专属覆盖；本文不展开                                                                          |
| `profiles.<name>` | 按激活的 profile | 配置层覆盖，由 `OMO_PROFILE` 等环境变量激活                                                         |

> `model_profile` / `model_profiles` / `memory` / `telemetry` / `git_master` / `side_panel` 等键写在顶层同样有效，但只有 Native 读取；也可放入 `[native]` 以明确作用域。OpenCode 遥测开关在 `[opencode].telemetry`。`disabled_skills` 在各层之间取并集，项目层不能重新启用用户层禁用的技能；Native 的 `telemetry.enabled` 默认为 `true`。

### 3.3 最小结构

```jsonc
// ~/.omo/omo.jsonc
{
  "$schema": "https://raw.githubusercontent.com/code-yeongyu/oh-my-openagent/dev/assets/omo.schema.json",
  "[native]": {
    "agents": {
      "<agent-id>": {
        "model": "<provider>/<model-id>",
      },
    },
    "categories": {
      "<category-id>": {
        "model": "<provider>/<model-id>",
      },
    },
  },
  "[opencode]": {
    "agents": {
      "<agent-id>": {
        "model": "<opencode-provider>/<model-id>",
      },
    },
    "categories": {
      "<category-id>": {
        "model": "<opencode-provider>/<model-id>",
      },
    },
  },
}
```

`agents` / `categories` 的键与内置角色同名时**逐字段覆盖**内置定义（只替换显式给出的字段），否则追加为自定义角色。仅使用一种形态时，可省略另一个配置块。

---

## 4. 模型选型与角色映射

Native 的模型选择分两层：

- **主 agent**：决定会话模型，由 `model_profile` 或 TUI 设置选择。
- **委派角色**：`agents` 与 `categories` 各自使用独立模型链，不读 `model_profile`。

### 4.1 内置 lane 与主模型

主 agent 使用会话模型。Desktop / headless 新建会话由 `model_profile` 选择；未设置时应用 **Daily · Normal**，若没有可服务档位，则依次尝试 Daily · Heavy、Obsessive · Normal、Obsessive · Heavy。官方不再提供 `recommended` profile：旧配置写 `"recommended"` 会得到同样的默认行为并记录一行日志，除非已定义同名链。

官方推荐集合的偏好顺序为：

`claude-opus-5-6` (medium) → `claude-opus-5-5` (medium) → `claude-fable-5-2` (xhigh) → `kimi-k3.1-pro` (max) → `gpt-6.3-astra` (medium) → `gpt-6.2-astra` (xhigh) → `gpt-6-astra` (xhigh) → `gpt-6.2-sol` (medium) → `gpt-6.1-sol` (medium) → `glm-5.3` (max)

| Lane               | ID             | 适用场景           | 模型链                                                                                                                                                                                     |
| ------------------ | -------------- | ------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Daily · Normal     | `daily-normal` | 日常任务的稳妥选择 | `claude-opus-5-6` (medium) → `claude-fable-5-2` (medium) → `kimi-k3.1-pro` (max)                                                                                                           |
| Daily · Heavy      | `daily-heavy`  | 多角度权衡后执行   | `claude-opus-5-6` (xhigh) → `claude-fable-5-2` (high) → `claude-fable-5-1` (xhigh)                                                                                                         |
| Obsessive · Normal | `geeky-normal` | 单任务深入思考     | `gpt-6.3-astra` (medium) → `gpt-6.2-astra` (medium) → `gpt-6.2-sol-fast` (medium) → `gpt-6.2-sol` (medium) → `gpt-6.1-sol-fast` (medium) → `gpt-6.1-sol` (medium) → `gpt-5.6-sol` (medium) |
| Obsessive · Heavy  | `geeky-heavy`  | 单任务全面推演     | `gpt-6.3-astra` (high) → `gpt-6.2-astra` (high)                                                                                                                                            |

5.1.189 源码中的 lane 与 category 链均以 GPT-6.3 Astra 为最新 Astra 模型，Claude 侧当前 Opus 为 5.6，本文以源码为准。

括号内是思考强度（`reasoning`），取值见 [5.1](#51-模型条目)。`gpt-6.3-*`、`gpt-6.2-*`、`gpt-6.1-*`、`gpt-5.6-*` 是四代模型；`geeky-normal` 首先尝试 GPT-6.3 Astra，再回退到 GPT-6.2 Astra、GPT-6.2 Sol、GPT-6.1 Sol 与 GPT-5.6 Sol。Opus 5.6 是当前 Opus（Opus 5.5 紧随其后），Fable 5.2 / Fable 5.1 仍作为 Daily · Heavy、`plan-consultant` 等链的后续档位保留。

每一档只在官方列出的 provider 上解析（见 [Agent-Model Matching Guide](https://github.com/code-yeongyu/oh-my-openagent/blob/dev/docs/guide/agent-model-matching.md)）——订阅在前、API 在后，OpenGateway / OpenRouter 等聚合器不参与。档位 provider 都不可用时，不会换用其他 provider 的同名模型。

#### 自定义 profile

`model_profile` 有三类取值：

- **内置 lane ID**：如 `"model_profile": "daily-normal"`。
- **自定义链**：在 `model_profiles.<name>` 定义有序链，再让 `model_profile` 指向该名称。
- **pin**：指定 `provider/model`，如 `"model_profile": "qwen-token-plan-cn/kimi-k3.1-pro"`；任何包含 `/` 的值都按 pin 处理。

本配置使用自定义链，以 K3.1 Pro 为主、GLM 5.4 为回退：

```jsonc
{
  "[native]": {
    "model_profiles": {
      "token-plan-cn": {
        "display_name": "Alibaba Token Plan (China)",
        "caution": "Kimi K3.1 Pro 的思考 token 消耗较高",
        "models": [
          {
            "model": "qwen-token-plan-cn/kimi-k3.1-pro",
            "reasoning": "max",
          },
          {
            "model": "qwen-token-plan-cn/glm-5.4",
            "reasoning": "max",
          },
        ],
      },
    },
    "model_profile": "token-plan-cn",
  },
}
```

**Kimi K3.1 Pro 的能力与用途**：官方 Daily · Normal 第三档，5.1.52 起默认 Kimi 模型；官方为 Sisyphus / Sisyphus-Junior / Atlas 提供 K3.1 提示，`plan-consultant`、`visual-engineering`、`unspecified-high` 的内置链同样包含它。它支持 1M 上下文、1M 输出、图片输入和 `low` / `medium` / `high` / `max`。官方为其提供 Claude 风格的编排、规划、设计与写作路径；主要限制为 thinking token 消耗较高。主编排使用 `max`（与官方 lane 一致）；执行型子角色可使用 `high` 以控制成本。

#### TUI 设置

**交互式 TUI 不应用 `model_profile`**。TUI 启动模型来自 `~/.omo/agent/settings.jsonc`（或 `settings.json`）的 `defaultProvider` / `defaultModel`；在 TUI 内用 `/model` 选择后按 `Ctrl+S` 可存为默认。本目录的 [agent/settings.json](agent/settings.json) 与 [agent/keybindings.json](agent/keybindings.json) 提供了与 pi 同步的界面设置与按键（工具集沿用 OmO 默认）。

```jsonc
{
  "defaultProvider": "qwen-token-plan-cn",
  "defaultModel": "kimi-k3.1-pro",
  "defaultThinkingLevel": "max",
}
```

#### 注意事项

- `model_profile` 只作用于**新建 Desktop / headless 会话**；`--model`、scoped model、resume、fork 保留各自模型，profile 不覆盖。
- 应用结果不写回配置文件，仅当前会话生效；会话中途故障走引擎自身的 `retry.fallbackChains`，不按 profile 回退。
- **Risky model warning** 在 `${provider}/${model} ${name}` 含 `qwen` 或 `minimax` 时出现，与是否推荐模型无关。`qwen-token-plan-cn` 上即使运行 `kimi-k3.1-pro` / `glm-5.4` 也会触发；如需消除，应改用不含这两个词的 provider（如 `alibaba-token-plan` / `alibaba-token-plan-cn`，需对应凭据）。若找不到任何推荐模型，另有 non-recommended 警告。
- 官方只对推荐集合中的模型验证过编排提示；集合外模型（Qwen、DeepSeek）可作为委派模型，但官方不支持其作为主 agent。K3.1 Pro 在集合内。
- `qwen4-max` 的提供商 / OpenCode 元数据支持图片 / 视频 / PDF（Native 当前模型目录仅声明文本与图片），但不在官方调优集合，官方不支持其作为主 agent；可作为委派模型。
- 自定义链中，带 provider 前缀的条目只在该 provider 解析；裸模型 ID 可匹配任意 provider。`model_profiles.<name>` 与内置 lane 同名时**整体替换**，不逐字段合并。
- `model_profiles.<name>.models` 可引用 `models` 目录短名，也可使用 `provider/model:level` 字符串或 `{ model, reasoning, ... }` 对象。

### 4.2 Native 委派角色

主 agent 通过 `task` 工具委派，有两种目标：

- `task(subagent_type: "<name>", ...)`：指定**由谁执行**，目标是三个精选只读 agent（`plan-consultant` / `plan-reviewer` 需满足计划流条件）。
- `task(category: "<id>", ...)`：指定**以何种能力档与提示执行**，目标是 category worker。

category worker 是全新会话，不能再委派，以避免递归。

内置链按 provider 优先级列出：每档只在指定 provider 解析，引擎取第一个可服务档位。同名模型在不同 provider 上可能不是同一引用（如内置链 `deepseek-flash` 与 Token Plan 的 `deepseek-v4.1-flash-1214`）。

#### Agents

| Agent             | 调用方式                                      | 职责                                                                          |
| ----------------- | --------------------------------------------- | ----------------------------------------------------------------------------- |
| `explore`         | `task(subagent_type: "explore", ...)`         | 代码库与外部文档 / 上游源码检索：定位符号、文件与实现，并引用文档与提交链接   |
| `plan-consultant` | `task(subagent_type: "plan-consultant", ...)` | 计划前置审查：识别隐藏意图、歧义与缺失的验收标准（需 `/ulw-plan` 计划流）     |
| `plan-reviewer`   | `task(subagent_type: "plan-reviewer", ...)`   | 计划评审：清晰度、可验证性与完整性；每次调用一轮评审（需 `/ulw-plan` 计划流） |

三者均为只读工具策略，并各自具有内置链：

- `explore`：`kimi-for-coding-highspeed` (off) → `gpt-6-luna-fast` (low) → `claude-haiku-5-5` (medium) → `deepseek-flash` (max) → `qwen3.7-plus` → `minimax-m2.7`。
- `plan-consultant`：`claude-fable-5-2` (max) → `claude-fable-5-1` (max) → `claude-opus-5-6` (max) → `claude-opus-5-5` (max) → `kimi-k3.1-pro` (max) → `kimi-k3` (max)。
- `plan-reviewer`：`gpt-6.3-astra` (xhigh) → `gpt-6.3-astra` (high) → `claude-opus-5-6` (max) → `claude-opus-5-5` (max) → `gemini-4-argon` (high) → `gemini-3.1-pro` (high) → `glm-5.2`。

补充规则：

- `plan-consultant` / `plan-reviewer` 仅在请求过 `/ulw-plan`、触碰 `.omo/plans/*.md` 且尚未调用 `ulw-execute` 时可用（plan-gated）；配置模型仅改变模型，不解除限制。
- `librarian` 自 5.1.168 起不再是内置 agent；外部文档与上游源码研究统一由 `explore` 完成。旧 `agents.librarian` 配置会被 Native 忽略，`subagent_type: "librarian"` 需改为 `explore`。
- 写内置名称时仅覆盖显式字段，其余保留内置值；写其他名称会追加为自定义 agent。
- `metis` / `momus` 作为别名的窗口已在 5.0.0-beta.51 后关闭：写 `agents.metis` 会定义普通自定义 agent，`subagent_type: "metis"` 也不再解析到内置角色。
- ulw-loop 内部使用三个评审 agent：`omo-native-code-reviewer`（按 `unspecified-high`）、`omo-native-gate-reviewer`（按 `deep`，回退 `unspecified-high`）、`omo-native-qa-executor`（按 `deep`，回退 `unspecified-low`）。它们没有独立模型链，随 category 配置变化；category 不可用时对应评审也不可用。

#### Categories（6 个）

| Category             | 用途                                                              | 内置链（节选）                                                                                                                                                                                                            | 可用条件                                 |
| -------------------- | ----------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------- |
| `architect`          | 系统设计与广泛调试；默认可直接实现，标记 advisory-only 时只给建议 | `claude-fable-5-2` (xhigh) → `claude-fable-5-1` (xhigh)                                                                                                                                                                   | `claude-fable-5-2` 或 `claude-fable-5-1` |
| `visual-engineering` | 前端、UI/UX、样式、动画、设计系统                                 | `claude-fable-5-2` (max) → `claude-fable-5-1` (max) → `claude-opus-5-6` (max) → `claude-opus-5-5` (max) → `kimi-k3.1-pro` (max)                                                                                           | 链上至少一档                             |
| `deep`               | 单目标、单交付物的深度执行：先追踪机制再修改                      | `gpt-6.3-astra` (medium) → `gpt-6.2-astra` (medium)                                                                                                                                                                       | `gpt-6.3-astra` 或 `gpt-6.2-astra`       |
| `quick`              | 琐碎任务：单文件改动、typo                                        | `gpt-6-luna-fast` (low) → `claude-haiku-5-5` (medium) → `deepseek-flash` (off) → `qwen3.6-flash` (low) → `minimax-m3` → `minimax-m2.7` → `grok-4.20-0309-non-reasoning` → `glm-5.3-flash` (low) → `mimo-v2.6-flash` (low) | 链上至少一档                             |
| `unspecified-low`    | 不属于其他 category 的通用低强度任务                              | `claude-sonnet-5-5` (medium) → `mimo-v2.6-pro` (high) → `grok-4.7` (xhigh) → `glm-5.3` (high) → `gpt-6.2-sol` (medium) → `gpt-6.1-sol` (medium) → `gpt-5.6-sol` (medium) → …                                              | 链上至少一档                             |
| `unspecified-high`   | 不属于其他 category 的通用高强度任务                              | `claude-opus-5-6` (medium) → `claude-opus-5-5` (medium) → `glm-5.3` (max) → `kimi-k3.1-pro` (max)                                                                                                                         | 链上至少一档                             |

规则与门控：

- `deep` 每次只接受一个目标与一个交付物；多个目标应并行发起多个 `deep`。5.1.108 起 `deep-low` / `deep-high` 合并为 `deep`，旧名称仍加载为 `deep`，启动迁移会改写已保存配置。
- 5.1.168 起退役并归并旧分类：`artistry` → `visual-engineering`，`git` → `quick`，`writing` → `unspecified-low`，`ultrabrain` → `deep`；若新旧名称同时出现，规范名称优先。Git 任务使用 `quick` 搭配 `git` skill。
- 未配置的 category 只有满足门控才出现在委派列表：`architect` 需要 `claude-fable-5-2` 或 `claude-fable-5-1`；`deep` 需要 `gpt-6.3-astra` 或 `gpt-6.2-astra`；其余需要链上至少一档可服务。`omo doctor` 会列出不可用 category 及修复方式。
- `visual-engineering` 的内置链包含 Fable 5.2 / 5.1、Opus 5.6 / 5.5 与 K3.1 Pro，不包含 Argon（自 5.1.140 起）。
- 示例 provider `qwen-token-plan-cn` 不在多数内置链的 provider 白名单中；它提供 `kimi-k3.1-pro` 与 `deepseek-v4.1-flash-1214`，但不含 Claude / GPT / Gemini，除 `unspecified-low` 内置链可直接命中 `qwen-token-plan-cn/qwen3.8-max` 外，其余 5 个 category 的内置默认均不可用；本配置仍逐一显式覆盖全部 6 个 category（见 [1.1](#11-模型分配)）。
- 显式配置 `categories.<name>.model` / `models` 即解除门控：category 始终可选并按配置运行；配置模型不可用时不会回退到内置链。
- 内置链的思考强度是请求值；模型仅支持开关时会归一化（见 [5.1](#51-模型条目)）。
- “内置链（节选）”只表示优先级，不能据此判断可用性；以 `omo doctor` 为准。

### 4.3 OpenCode 委派角色

OpenCode 插件配置写在 `~/.omo/omo.jsonc` 的 `[opencode]` 块（也可写入项目级 `.omo/omo.jsonc`）。该块是 freeform 记录，由插件按自己的 schema 校验；共享 `agents` / `categories` 等顶层键对插件也生效，`[opencode]` 中的同名键覆盖共享值。模型引用同样是 `provider/model`，但 provider ID 用 OpenCode 侧命名；用 `opencode models` 查询、`opencode auth list` 查看登录。

与 Native 不同，OpenCode 插件通过 `agents` / `categories` 逐角色指定模型，没有 `model_profile`。插件还提供 `disabled_agents`、`agent_order`、`permission`、`prompt_append`、`category` 继承等字段；`fallback_models` 是旧写法，新配置应使用 `models`。

#### Agents（10 个）

| Agent               | 模式     | 职责                                                                                 |
| ------------------- | -------- | ------------------------------------------------------------------------------------ |
| `sisyphus`          | primary  | 主编排与默认入口：理解目标、选择路由、派发任务、验证结果                             |
| `hephaestus`        | primary  | 自主深度执行：只给目标，自主探索并完成                                               |
| `prometheus`        | primary  | 规划者：访谈需求并产出计划；只读，仅可写 `.omo/` 下的 md（由内置 hook 实施）         |
| `atlas`             | primary  | 计划执行指挥：读取计划、派发任务、汇总并验证                                         |
| `oracle`            | subagent | 只读顾问：架构决策、疑难调试、多系统权衡                                             |
| `metis`             | subagent | 计划前置审查：识别隐藏意图、歧义与缺失的验收标准                                     |
| `momus`             | subagent | 计划评审：清晰度、可验证性与完整性                                                   |
| `sisyphus-junior`   | subagent | 代码执行者：不参与编排；`task` 被禁用，研究型子 agent 只能通过 `call_omo_agent` 调用 |
| `explore`           | subagent | 代码库与外部文档 / 上游源码检索                                                      |
| `multimodal-looker` | subagent | 图片、PDF、图表与截图分析                                                            |

四个 primary agent 的默认顺序是 `sisyphus` → `hephaestus` → `prometheus` → `atlas`：前两者是会话入口（编排式 / 自主式），后两者构成先规划后执行的计划流。

当前内置链：

- `sisyphus`：Claude Opus 5.6 → Claude Opus 5.5 → `kimi-k3.1-pro` → `kimi-k3` → GPT-5.6 Sol → GLM 5.2。
- `prometheus` / `metis`：Claude Fable 5.2 / 5.1 → Claude Opus 5.6 / 5.5 → `kimi-k3.1-pro` → `kimi-k3`。
- `atlas` / `sisyphus-junior`：Claude Sonnet 5 → `kimi-k3.1-pro` → GPT-5.6 Sol → MiniMax M3 / M2.7。
- `explore`：Kimi HighSpeed (off) → GPT-6 Luna Fast (low) → Claude Haiku 5.5 (medium) → DeepSeek Flash (max) → Qwen3.7 Plus → MiniMax M2.7。
- `oracle`：GPT-5.6 Sol (xhigh / high) → Gemini 4 Argon (high) → Gemini 3.1 Pro (high) → Claude Opus 5.6 / 5.5 (max) → GLM 5.2。
- `momus`：GPT-6.3 Astra (xhigh / high) → Claude Opus 5.6 / 5.5 (max) → Gemini 4 Argon (high) → Gemini 3.1 Pro (high) → GLM 5.2。
- `multimodal-looker`：GPT-5.6 Sol (low) → `kimi-k3.1-pro` → GLM-4.6v → GPT-6 Luna。
- `hephaestus`：只有 GPT-6 Sol / GPT-5.6 Sol；非 GPT 模型会被 `no-hephaestus-non-gpt` hook 拦截，Token Plan 上不可用。

#### Categories（5 个）

OpenCode 插件的 category 集合为 `visual-engineering`、`deep`、`quick`、`unspecified-low`、`unspecified-high`（不含 `architect`）。5.1.168 起 `artistry` / `git` / `writing` / `ultrabrain` 已退役并分别归并到 `visual-engineering` / `quick` / `unspecified-low` / `deep`；5.1.108 起 `deep-low` / `deep-high` 合并为 `deep`。

与 Native 不同，插件不会因内置链不可用而隐藏 category：所有合并后的 category 都会出现在 `availableCategories` 中；因此应在 `[opencode].categories.<name>` 中显式配置 `model` / `models`，将选型固定到当前 provider 可服务的模型，见 [1.1](#11-模型分配)。

#### 与 OmO Native 的差异

| 维度            | OmO Native                                                                     | OpenCode 插件                                                                                     |
| --------------- | ------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------- |
| 形态            | 独立 `omo` 命令，senpi 引擎内置 OMO                                            | OpenCode 1.4+ / 2 的插件                                                                          |
| 主 agent 模型   | `model_profile`（内置 lane / 自定义链 / pin）；TUI 不使用                      | 由 OpenCode 会话模型决定；primary agent 可用 `agents.<name>.model` 覆盖，插件不读 `model_profile` |
| Agent 名单      | `explore`、`plan-consultant`、`plan-reviewer` + 三个 `omo-native-*` 评审 agent | 上表 10 个 agent                                                                                  |
| Category 可用性 | 未配置时按门控与内置链过滤，不可用链不出现在委派列表                           | 所有合并后的 category 都列出，不做不可用链过滤                                                    |
| 图像分析        | 由会话模型处理                                                                 | 由 `multimodal-looker` agent 处理                                                                 |
| 配置块          | `[native]` 为类型化块，受 schema 校验                                          | `[opencode]` 为 freeform 块，由插件 schema 校验                                                   |
| 扩展机制        | senpi 扩展与内置 skills                                                        | OpenCode 插件 hooks / skills / commands                                                           |

### 4.4 GLM 模型

Token Plan 提供 `glm-5.4`，支持 1M 上下文、131K 输出、图片输入与 `low` / `high` / `max`。该模型当前无专用 prompt preset，prompt source 为 `dynamic-prompt`（K3.1 Pro 为 `prompt-preset:kimi-k3-1`）。

本配置的 GLM 委派角色（`plan-reviewer`、`oracle`、`momus`）使用 `glm-5.4`（max）。

其余角色配置：

- **`deep` 使用 `qwen4-max` (xhigh)**：提供商元数据支持文本、图片、视频与 PDF（Native 当前模型目录仅声明文本 / 图片输入），输出上限 262K，`xhigh` 为其最高思考档，用于深度执行与多模态工作。
- **B 档使用 `deepseek-v4.1-flash-1214`**：2026-12-14 快照，改进了长程 agent 任务、computer use 与项目构建；支持 `low` / `high` / `max` 与图片输入，上下文 1M、输出 384K；`explore` / `quick` / `unspecified-low` 统一使用 `reasoning: max`。`deepseek-v4.1-flash-1017` 仍作为上一快照可用。
- **执行型角色使用 `kimi-k3.1-pro` (max)**：`atlas`（计划执行指挥）与 `sisyphus-junior`（代码执行者）。
- **评审角色使用 `glm-5.4` (max)**：`plan-reviewer`（Native）与 `oracle` / `momus`（OpenCode），与主模型 K3.1 Pro 保持不同家族。

### 4.5 多模态

Native 没有独立 multimodal agent，图片交由当前会话模型：

- 主模型 `kimi-k3.1-pro` 支持图片，Token Plan 上的输入模态是文本 + 图片，不含视频 / PDF。`qwen4-max` 在提供商与 OpenCode 元数据中支持文本、图片、视频与 PDF，但 Native 当前模型目录只声明了文本与图片输入；Native 内直接附件仍以图片为主，视频 / PDF 需借助工具 / 技能或改用 OpenCode 侧处理。
- `glm-5.4` 也支持图片；`deepseek-v4.1-flash`、`kimi-k2.6`、`kimi-k2.7-code` 等同样可做视觉任务，但上下文和输出上限不同。
- 若需由视觉模型执行委派的多模态工作，可将 `deep` 固定到 `qwen4-max`（OpenCode 的 `multimodal-looker` 也已固定到它）；本配置即采用该方式，以保留其多模态能力。`deepseek-v4.1-flash-1214`（以及 1017 快照）支持图片，可作为 B 档视觉快速模型（Native 与 OpenCode 均可使用）。

---

## 5. 字段参考

完整定义见 [JSON Schema](https://raw.githubusercontent.com/code-yeongyu/oh-my-openagent/dev/assets/omo.schema.json)。本文仅列所用到的规范字段。

### 5.1 模型条目

| 字段               | 类型   | 说明                                                                                                      |
| ------------------ | ------ | --------------------------------------------------------------------------------------------------------- |
| `model`            | string | 模型引用；支持 `provider/model`、目录短名与 `:level` 后缀；同时有后缀与 `reasoning` 时以 `reasoning` 为准 |
| `reasoning`        | string | 思考强度；也接受提供商自定义档位                                                                          |
| `temperature`      | number | 采样温度，0–2；越高输出越随机                                                                             |
| `top_p`            | number | 核采样概率，0–1；越小候选范围越窄                                                                         |
| `max_tokens`       | number | 输出 token 上限                                                                                           |
| `provider_options` | object | 透传给提供商的请求选项                                                                                    |

`variant`、`reasoningEffort` 是 `reasoning` 的兼容旧写法；`maxTokens` 映射到 `max_tokens`。模型条目可以是字符串（`provider/model:level`）或包含上述字段的对象。

`reasoning` 规范取值：

| 取值                                  | 含义                               |
| ------------------------------------- | ---------------------------------- |
| `off`                                 | 关闭思考                           |
| `minimal` / `low` / `medium` / `high` | 思考强度递增                       |
| `xhigh`                               | 高于 `high` 的高档，仅部分模型提供 |
| `max`                                 | 模型支持的最高档                   |
| `auto`                                | 由引擎决定                         |

写入模型不支持的档位会归一化；仅支持开关的模型，`off` 关闭思考，其余按开启处理。

### 5.2 Agent 字段

| 字段                  | 类型                         | 说明                                                                                                                               |
| --------------------- | ---------------------------- | ---------------------------------------------------------------------------------------------------------------------------------- |
| `model`               | string                       | 单模型，等价于仅含一项的 `models`                                                                                                  |
| `models`              | array                        | 有序模型链，条目为字符串或模型条目对象                                                                                             |
| `models_distribution` | `sequential` / `round_robin` | 新任务依次轮换链的起始模型，默认 `sequential`                                                                                      |
| `reasoning`           | string                       | 思考强度                                                                                                                           |
| `temperature`         | number                       | 采样温度，0–2                                                                                                                      |
| `top_p`               | number                       | 核采样概率，0–1                                                                                                                    |
| `max_tokens`          | number                       | 输出 token 上限                                                                                                                    |
| `provider_options`    | object                       | 透传给提供商的请求选项                                                                                                             |
| `description`         | string                       | 角色描述                                                                                                                           |
| `prompt`              | string                       | 覆盖系统提示                                                                                                                       |
| `prompt_append`       | string                       | 追加到系统提示                                                                                                                     |
| `tools`               | `record<string, boolean>`    | 工具开关：`true` 启用、`false` 禁用；未列出的工具保持内置策略；`disallowed_tools` 是另一种禁用方式（字符串列表），两者不应同时使用 |
| `permission`          | object                       | 工具权限映射；主要在 OpenCode 侧使用                                                                                               |
| `execution_mode`      | `in-process` / `process`     | `in-process` 与父会话同进程，`process` 为独立进程；精选内置 agent 固定为 in-process                                                |
| `background`          | boolean                      | 默认后台运行                                                                                                                       |
| `max_depth`           | number                       | 允许的最大委派深度（仅 agent；category worker 不能再委派）                                                                         |
| `allowed_subagents`   | string[]                     | 允许调用的子 agent                                                                                                                 |
| `disallowed_tools`    | string[]                     | 禁用的工具                                                                                                                         |
| `max_turns`           | number                       | 最大回合数                                                                                                                         |
| `disable`             | boolean                      | 禁用该 agent                                                                                                                       |

精选内置 agent 默认使用只读工具策略；可用 `tools` 覆盖。`variant` / `reasoningEffort` 为兼容旧写法；`fallback_models` 不是共享 agent 的规范字段，应使用 `models`。

### 5.3 Category 字段

| 字段                  | 类型                         | 说明                                                                                                                   |
| --------------------- | ---------------------------- | ---------------------------------------------------------------------------------------------------------------------- |
| `model`               | string                       | 单模型                                                                                                                 |
| `models`              | array                        | 有序模型链                                                                                                             |
| `models_distribution` | `sequential` / `round_robin` | 新任务依次轮换链的起始模型，默认 `sequential`                                                                          |
| `reasoning`           | string                       | 思考强度                                                                                                               |
| `description`         | string                       | 用途描述，展示于 task 提示中                                                                                           |
| `prompt_append`       | string                       | 追加到系统提示                                                                                                         |
| `temperature`         | number                       | 采样温度，0–2                                                                                                          |
| `top_p`               | number                       | 核采样概率，0–1                                                                                                        |
| `max_tokens`          | number                       | 输出 token 上限                                                                                                        |
| `provider_options`    | object                       | 透传给提供商的请求选项                                                                                                 |
| `tools`               | `record<string, boolean>`    | 工具开关：`true` 启用、`false` 禁用；未列出的工具保持该 category 内置策略（category 无 `disallowed_tools` 字段）       |
| `max_prompt_tokens`   | number                       | 委派任务的提示 token 上限                                                                                              |
| `is_unstable_agent`   | boolean                      | 标记不稳定，强制后台监控；模型 ID 含 `gemini` / `minimax` 时自动启用                                                   |
| `warn_unavailable`    | boolean                      | 是否输出“链不可用”提示；该字段存在于 OpenCode schema，不可用链提示的抑制属于 Senpi/core `task` 行为，Native 由引擎过滤 |
| `disable`             | boolean                      | 禁用该 category                                                                                                        |

`fallback_models`、`variant`、`reasoningEffort`、`maxTokens`、`thinking`、`textVerbosity` 是兼容旧写法；新配置应使用 `models`、`reasoning`、`max_tokens` 与 `provider_options`。

### 5.4 模型目录与模型 profile

顶层 `models` 是共享目录，两个形态都可引用；`[native]` 内的 `models` 只对 Native 生效。目录把短名映射到 `{ model, reasoning? }`，使用处仍可覆盖思考强度。目录条目以 `provider/model` 固定；两个形态 provider ID 不同时，需分别配置或在各自 harness 块内覆盖。目录循环会被检测并报告为 `model_catalog_cycle`，不会无限展开。

```jsonc
{
  "[native]": {
    "models": {
      "flagship": {
        "model": "qwen-token-plan-cn/kimi-k3.1-pro",
        "reasoning": "max",
      },
      "fast": {
        "model": "qwen-token-plan-cn/deepseek-v4.1-flash-1214",
        "reasoning": "max",
      },
    },
    "categories": {
      "unspecified-high": {
        "model": "flagship",
      },
      "quick": {
        "model": "fast",
        "reasoning": "high",
      },
    },
  },
}
```

模型 profile 的两个键（仅 Native 读取）：

| 键               | 类型   | 说明                                                                                      |
| ---------------- | ------ | ----------------------------------------------------------------------------------------- |
| `model_profiles` | object | 命名模型链。名称与内置 lane 同名时整体替换该内置链；其他名称新增一条                      |
| `model_profile`  | string | 当前使用的 profile ID，或包含 `/` 的 `provider/model` pin；`recommended` 已退役但仍被容忍 |

`model_profiles.<name>` 支持 `display_name`（可选展示名，缺省用 ID）、`caution`（可选界面提示）、`family`（`daily` / `geeky`）与 `tier`（`normal` / `heavy`）元数据，以及 `models`（有序链，条目与 category 的 `models` 相同）。同名覆盖是整体替换：仅写 `display_name` 会得到没有模型的 profile。

内置 lane 的 provider 白名单不包含 `qwen-token-plan-cn`，因此使用 Token Plan 的 K3.1 Pro 作为主编排时，需自定义 `model_profiles`，或将 `model_profile` 指定为 `qwen-token-plan-cn/kimi-k3.1-pro`（pin）。

---

## 6. 验证与排障

### 6.1 验证配置

```bash
omo doctor
omo doctor --models
omo --print-prompt-sizes -p hi
```

- `omo doctor` 检查 provider、config、category 可用性与运行环境。
- `omo doctor --models` 按 category 与 agent 列出当前会优先使用的模型、运行时的回退链及各档来源（`omo.json` / `built-in` / `category:*`），并显示主会话的 `model_profile` 解析结果。
- `--print-prompt-sizes` 不调用模型，可显示主模型实际使用的 prompt preset；K3.1 Pro 应显示 `prompt-preset:kimi-k3-1`，GLM 5.4 显示 `dynamic-prompt`。

### 6.2 常见问题

| 症状                                                           | 原因                                                                                               | 处理                                                                                                                                              |
| -------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------- |
| `omo doctor` 提示某些 category 不可用                          | 内置链门控未满足，或 provider 不含对应模型                                                         | 依据 `omo doctor` 的修复提示；或显式配置该 category 的 `model` / `models` 以解除门控                                                              |
| Desktop / headless 主模型不是 K3.1 Pro                         | `model_profile` 未设置、profile 名称错误，或 provider 未登录                                       | 检查 `[native].model_profile`；运行 `omo --print-prompt-sizes -p hi` 确认是否为 `prompt-preset:kimi-k3-1`；必要时执行 `/login qwen-token-plan-cn` |
| TUI 仍使用旧模型                                               | TUI 不读 `model_profile`                                                                           | 修改 `~/.omo/agent/settings.jsonc`（或 `settings.json`）的 `defaultModel`，或在 TUI 内 `/model` 后 `Ctrl+S`                                       |
| OpenCode 未列出 K3.1 Pro / GLM 5.4                             | `opencode models` 缓存过期                                                                         | 执行 `opencode models --refresh`，然后查询 `opencode models alibaba-token-plan-cn`                                                                |
| `bunx oh-my-openagent doctor` 提示插件 outdated                | 插件缓存版本落后                                                                                   | 按 [2.4](#24-更新-opencode-插件缓存) 更新缓存并重启 OpenCode                                                                                      |
| OpenCode 的 `hephaestus` 无法启动                              | 它只接受 GPT 模型                                                                                  | 设为 `disable: true`，或接入 GPT provider 后配置 GPT 模型                                                                                         |
| 出现 risky model warning                                       | provider 或模型名含 `qwen` / `minimax`                                                             | 预期行为；如需消除，可改用不含这两个词的 provider（如 `alibaba-token-plan`）                                                                      |
| `launch_spec_insecure`，process-mode task / `team_create` 失败 | `omo-ai` 安装目录中的文件属于 root                                                                 | 以当前用户重装 `omo-ai`，或对该文件执行 `sudo chown $USER ...`                                                                                    |
| 每次启动都提示 OpenCode edition 设置                           | 复制本配置后缺少 `_migrations` 标记                                                                | 预期提示；保留 `_migrations` 中的 `2026-09-opencode-routing-notice` 可使其仅提示一次                                                              |
| 旧配置包含 `deep-low` / `deep-high` 或已退役分类               | 5.1.108 合并 `deep`；5.1.168 退役 `artistry` / `git` / `writing` / `ultrabrain` 并移除 `librarian` | 分类自动归并（见 [4.2](#42-native-委派角色)），旧键可手动移除；`librarian` 改用 `explore`                                                         |
| 配置未生效                                                     | 项目级配置覆盖了用户级，或 JSONC 存在解析错误                                                      | `omo doctor` 查看 diagnostic；检查项目 `.omo/omo.jsonc` 与 `$HOME` 的合并顺序                                                                     |

---

## 附录 A Token Plan 模型速查

以下为本配置涉及的主要模型，取自示例提供商 `qwen-token-plan-cn` 的 `omo --list-models` 与 OpenCode 的模型元数据；模型清单会随提供商更新，使用前应重新查询。`K` / `M` 为 token 单位；“上下文”为单次请求总 token 上限，“输出”为单次回复上限；“思考强度”列出支持的 `reasoning` 取值，“开关”表示仅有开 / 关。

| 模型 ID                    | 上下文 | 输出 | 图片输入 | 思考强度                 | 本配置用途                 |
| -------------------------- | ------ | ---- | -------- | ------------------------ | -------------------------- |
| `kimi-k3.1-pro`            | 1M     | 1M   | ✓        | `low, medium, high, max` | 主 agent、规划、设计、写作 |
| `glm-5.4`                  | 1M     | 131K | ✓        | `low, high, max`         | 独立评审、深度推理         |
| `glm-5.3`                  | 1M     | 131K | —        | `low, high, max`         | 官方推荐集合内的 GLM 备选  |
| `qwen4-max`                | 1M     | 262K | ✓        | `off, low, high, xhigh`  | 深度执行、多模态分析       |
| `deepseek-v4.1-flash-1214` | 1M     | 384K | ✓        | `low, high, max`         | 检索、快速任务（B 档）     |
| `deepseek-v4.1-flash-1017` | 1M     | 384K | ✓        | `low, high, max`         | B 档上一快照               |
| `deepseek-v4.1-flash`      | 1M     | 384K | ✓        | `low, high, max`         | 检索、视觉快速模型         |
| `kimi-k2.7-code`           | 262K   | 16K  | ✓        | 开关                     | 短代码补全                 |

补充说明：

- `qwen4-max` 的提供商元数据支持文本、图片、视频与 PDF（Native 模型目录当前仅声明文本与图片），输出上限 262K，用于深度执行与多模态工作；`kimi-k3.1-pro` 在 Token Plan 上仅支持文本与图片。
- `deepseek-v4.1-flash-1214` 是 2026-12-14 更新，改进了长程 agent 任务、computer use 与项目构建；上下文 1M、输出 384K，支持图片与 `low` / `high` / `max`。`1017` 快照仍可用，但本配置已统一切换到 `1214`。
- `kimi-k2.7-code` 输出上限为 16K，适用于短代码补全而非长文生成。
- `qwen-token-plan-cn` 当前共 25 个模型，其中 14 个支持图片输入；完整清单以 `omo --list-models qwen-token-plan-cn` 为准。
- OpenCode 侧 provider 为 `alibaba-token-plan-cn`，当前 `opencode models` 缓存共 31 条：24 个文本模型 + 7 个图片 / 视频生成模型（`happyhorse-1.1-*` ×3、`qwen-image-2.0`、`qwen-image-2.0-pro`、`wan2.7-image`、`wan2.7-image-pro`）。文本侧包含 `deepseek-v4.1-flash-1214`、`glm-5.4`、`kimi-k3.1-pro`、`qwen4-max`、`qwen3.8-max` / `qwen3.8-flash` 等；具体旧模型是否列出以 `opencode models --refresh` 后的输出为准。`opencode` provider 另提供一批 `*-free` 模型。

---

## 附录 B 参考资料

- [Oh My OpenAgent 仓库](https://github.com/code-yeongyu/oh-my-openagent)
- [omo.dev/docs](https://omo.dev/docs)
- [Agent-Model Matching Guide](https://github.com/code-yeongyu/oh-my-openagent/blob/dev/docs/guide/agent-model-matching.md)
- [omo.json 参考](https://github.com/code-yeongyu/oh-my-openagent/blob/dev/docs/reference/omo-json.md)
- [安装指南](https://github.com/code-yeongyu/oh-my-openagent/blob/dev/docs/guide/installation.md)
- [JSON Schema](https://raw.githubusercontent.com/code-yeongyu/oh-my-openagent/dev/assets/omo.schema.json)
- [models.dev](https://models.dev/)

_本文档基于 Oh My OpenAgent 公开文档及 OmO Native 5.1.189（senpi 2026.12.23-7）、OpenCode 插件 5.1.189、OpenCode 1.19.6 的源码编写。_
