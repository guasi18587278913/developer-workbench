# TasteLab：先在画布上批改，再让 AI 写代码

**归类**：瓜斯的产品开发脚手架 → UI 前端 → 动工前校准。

- **项目**：[PostHog/tastelab](https://github.com/PostHog/tastelab)。`Cargo.toml` 声明 MIT 许可，仓库暂无单独的 LICENSE 文件。
- **收录日期**：2026-12-18。
- **收录依据**：2026-12-17 资讯日报第 7 条；用户要求沉淀进前端工作流，并安装到本机。
- **核验版本**：v0.1.0（2026-12-09 发布），macOS arm64。
- **核验范围**：标“本机实测”的命令都跑过；标“按官方文档”的没在本机执行。

## 它是什么

一个本地网页画布，同时是一个 MCP 服务。

AI 写生产代码前，先把 HTML 草图、文案变体、选择题发到浏览器。你在页面上打分、点字直接改、在画板上画。点提交后，反馈按固定格式回到 AI 手里，它再动工。

只在本机跑：只监听 `127.0.0.1`；草图关在沙箱 iframe 里，读不到本地接口。

## 解决什么痛点

**以前**：AI 闷头写完整套组件 → 跑起来发现方向不对 → 你打字描述“标题别这么官方、卡片太挤” → 它改代码 → 再看。每一轮都在改真代码，费额度，也费耐心。

**现在**：AI 先出 3～5 个轻量草图 → 你在图上选、改字、画 → AI 拿到“选了哪个、哪句改成什么、哪块要画成什么样” → 生产代码只写一次。

返工从“改代码”前移到“改草图”。

## 和现有前端工作流怎么衔接

按 [UI 前端三层参考总览](../../README.md#ui-前端三层参考总览2026-12-09-整理) 的顺序，TasteLab 卡在“参考选好了、代码还没写”这一步。

| 场景 | 用不用 | 怎么用 |
| --- | --- | --- |
| 新页面、首屏、改版换骨（方向未定） | 用，最省额度 | 先从第 1 层[设计素材库](../../design-library/README.md)挑 2～3 个参考，让 AI 按参考出 3 个结构不同的草图，再加 1～2 个问题（信息密度、气质）。选定再写代码。 |
| 标题、按钮、空状态、付费墙文案 | 用 | `copy` 条目出 2～3 版；或在草图里给文字加 `data-copy-slot`，点字直接改。 |
| 第 3 层动效选型 | 用 | `animation` 条目并排放 3～4 种入场或悬停效果，选中一个再实现。 |
| 两个方案二选一 | 用 | `pair` 条目左右对比，点“Prefer A / Prefer B”。 |
| 自己也说不清想要什么 | 用 | `question` 加 `sketch` 画板：你自己画布局，PNG 原图直接回给 AI。 |
| 页面已经跑起来，只修间距、对齐、颜色 | 一般不用 | 真浏览器截图标注给 AI 更快。非要放进画布，用 `url` 条目嵌本地页面（只认 `localhost` 和 `127.0.0.1`）。 |
| 修 bug、改逻辑、接接口 | 不用 | 跟视觉无关。 |

**什么时候触发最省额度**

- 在写第一行框架代码之前开。代码写完再开，只剩打分，省不掉返工。
- 一轮放 4～6 个条目（官方建议，上限 12）。少于 3 个比不出差别，太多看不过来。
- 方向对了就别再开新一轮，直接让它写。
- 方向全错时，在“Summary & Submit”里选“Wrong direction — rethink from scratch”，让它换思路重开一轮。

**画布上怎么批改**

- 键盘打分：`A` 接受，`M` 待定，`R` 否决。
- 点草图里的文字直接改，AI 收到的是“原句 → 新句”。
- 最后进“Summary & Submit”，选整体方向，点“Submit to agent”。

## 安装（macOS / Linux）

官方一键脚本（按官方文档）。它会下载、核对 SHA-256，再装到 `~/.local/bin/tastelab`：

```bash
curl -fsSL https://raw.githubusercontent.com/PostHog/tastelab/main/install.sh | sh
```

想先看清再装，用下面这段（本机实测，钉死版本）：

```bash
V=v0.1.0; A=tastelab-darwin-arm64.tar.gz   # Intel Mac 换 darwin-x64；Linux 换 linux-x64 或 linux-arm64
cd "$(mktemp -d)"
curl -fsSLO "https://github.com/PostHog/tastelab/releases/download/$V/$A"
curl -fsSLO "https://github.com/PostHog/tastelab/releases/download/$V/$A.sha256"
shasum -a 256 -c "$A.sha256"          # 必须输出 OK，否则停下
tar -xzf "$A" && install -m 755 "${A%.tar.gz}" ~/.local/bin/tastelab
tastelab --version                    # tastelab 0.1.0
```

`~/.local/bin` 不在 PATH 里的话，先加上：`export PATH="$HOME/.local/bin:$PATH"`。

## 接入 Agent

**路径先说清楚**：配置文件不认 `~`。在命令行里写 `~/.local/bin/tastelab` 没问题，shell 会先展开成绝对路径再写进配置。手改配置文件时，写 `tastelab`（要求它在 PATH 里），或者写绝对路径 `/Users/<你的用户名>/.local/bin/tastelab`。从 Dock 启动的桌面 App 不一定拿得到终端的 PATH，写绝对路径更稳。

改完配置，新开一个会话最稳。本机观察到：已开着的 Antigravity 会话会自动热加载；已开着的 Claude Code 会话不会，要新开。

### Claude Code（本机实测）

```bash
claude mcp add --scope user --transport stdio tastelab -- ~/.local/bin/tastelab mcp
claude mcp list        # 应看到 tastelab ... ✔ Connected
```

`--scope user` 表示所有项目都能用。只想给某个仓库用，就在仓库根目录放 `.mcp.json`（见下方“通用 JSON”）。

### Codex（本机实测）

在 `~/.codex/config.toml` 的 `[mcp_servers]` 区域加一段：

```toml
[mcp_servers.tastelab]
command = "/Users/<你的用户名>/.local/bin/tastelab"
args = ["mcp"]
tool_timeout_sec = 900.0   # 人批改要几分钟，别让工具先超时
```

验证：`codex mcp get tastelab`，应看到 `enabled: true`。

`tool_timeout_sec` 不是官方模板里的，是本机补的。TasteLab 默认最多等 15 分钟（900 秒），这里把超时对齐。

官方也给了命令写法：`codex mcp add tastelab -- tastelab mcp`。本机没用它，手动加段更容易确认没动到别的配置。

### Antigravity（本机实测）

```bash
agy mcp add tastelab ~/.local/bin/tastelab mcp
agy mcp list           # 应看到 tastelab  stdio  enabled
```

这条命令写入 `~/.gemini/config/mcp_config.json`。Antigravity 桌面版和 `agy` 命令行共用这份全局配置。

### 通用 JSON（项目级 `.mcp.json`、Cursor 等，按官方文档）

```json
{
  "mcpServers": {
    "tastelab": {
      "command": "tastelab",
      "args": ["mcp"]
    }
  }
}
```

Cursor 放 `~/.cursor/mcp.json` 或项目里的 `.cursor/mcp.json`。OpenCode 的格式不同，见[官方 README](https://github.com/PostHog/tastelab#connect-an-mcp-client)。

## 多个会话共用一个标签页：`tastelab serve`

默认每个 Agent 会话各起一个 TasteLab。端口 4179 被占就顺延到 4180，于是会开出好几个标签页。

同时开几个 Agent 做前端时，改用常驻模式（本机实测）：

```bash
tastelab serve --port 4179     # 启动时会自动开浏览器；不想弹窗加 --no-open
```

- 画布：`http://127.0.0.1:4179`
- MCP 地址：`http://127.0.0.1:4179/mcp`（Streamable HTTP）

本机实测过这个地址能握手，并且能列出两个工具。各 Agent 改接 HTTP 的写法如下（按各家 CLI 帮助写，本机没挂）：

```bash
claude mcp add --scope user --transport http tastelab-shared http://127.0.0.1:4179/mcp
agy mcp add tastelab-shared http://127.0.0.1:4179/mcp
```

```toml
# Codex：~/.codex/config.toml
[mcp_servers.tastelab-shared]
url = "http://127.0.0.1:4179/mcp"
tool_timeout_sec = 900.0
```

- `serve` 在前台常驻，用完按 Ctrl+C 关掉。没开 `serve` 时连不上 HTTP 版，这是正常的。
- 平时用 stdio 版就够了。stdio 版和 HTTP 版同时挂着，Agent 会看到两套同名工具，容易混。

## 拿来就用的提示词

**① 新页面 / 改版换骨**

```text
先别写代码。用 TasteLab 开一轮：2 个校准问题（参考站点、信息密度），加 3 个结构完全不同的版式草图，不要同一张卡片换颜色。等我在画布上提交，再按我选的方向写生产代码。
```

**② 改文案**

```text
用 TasteLab 给【页面或模块】的文案开一轮：3 版文案（直接、专业、亲切），再给 2 个带 data-copy-slot 的 UI 草图，让我直接点标题和按钮改字。按我改完的原句落地，不要再润色。
```

**③ 动效或布局二选一**

```text
用 TasteLab 给【组件】做 4 种入场动效，再加 1 组左右对比（紧凑 vs 宽松）。等我反馈后，只把选中的那个用当前项目的框架实现。
```

方向全错时补一句：`上一轮都不对。开一轮短的：1 个问题问我参考产品，1 个画板让我自己画，再给 2 个完全不同的思路。`

## 用的时候注意

- 第一次在仓库里开轮次，会生成 `.tastelab/rounds/`，里面是草图 HTML。它自带 `.gitignore`，不会进 Git。
- 批改反馈和手绘 PNG 存在 `~/.config/tastelab/state/`，不在仓库里。
- `create_round` 会一直等你点提交，默认最多 15 分钟。客户端先超时了，让 AI 带上 `round_id` 调 `get_feedback` 取回，不用重开。
- stdio 模式一启动就占 4179 端口；要等 AI 调 `create_round`，才会打开浏览器。
- 草图只是 HTML 草稿。定了方向，让 AI 按项目的框架重写，别把草图代码直接搬进项目。
- 想让草图套用项目的颜色、字体、圆角：在仓库里跑 `tastelab init`，然后改 `.tastelab/tastelab.toml` 里的 `[tokens.light]`、`[tokens.dark]`，或在 `css_files` 里指向项目自己的 CSS。

## 本机状态（2026-12-18）

- 已装 v0.1.0 到 `~/.local/bin/tastelab`；SHA-256 与官方校验文件、GitHub 发布记录三方一致。
- MCP 握手实测：`tools/list` 返回 `create_round`、`get_feedback`，进程退出干净。
- 已接入 Claude Code（用户级）、Codex、Antigravity，均为 stdio 版。
- 还没在真实项目里跑完整一轮批改，效果待补。

[返回 UI 前端](../../README.md#ui-前端)
