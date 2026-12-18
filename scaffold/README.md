# 瓜斯的产品开发脚手架

开发产品时可查找和复用的方法、提示词、设计参考与工具。只保存我明确要求记录的内容，收藏与实际使用效果分别标注。

## 产品方案

### 陌生架构师审查

- **内容**：[方案压力测试：陌生架构师审查](product-planning/solution-stress-test.md)。
- **用途**：开发前，让另一个 AI 审查方案中的隐含假设、过度设计和风险。
- **收录依据**：用户于 2026-10-13 明确要求记录并保留。
- **状态**：完整提示词已保存；本次确认保留，不新增使用效果结论。

## UI 前端

### UI 前端三层参考总览（2026-12-09 整理）

按做页面时从骨架到细节的顺序归类，只保留当前主力使用的三层参考：

| 层级 | 解决什么问题 | 当前收录资产 | 入口 |
| --- | --- | --- | --- |
| 第 1 层：整站构图与审美 | 先定页面风格、版式与分区结构 | Framesbase 701 份设计素材库（349 整页/首屏、91 模块、43 应用界面、218 动态背景、6 外链项目，已按 31 种组件归档）＋ 4 个在线视觉灵感站（Framer / Curated / Landing Love / Godly） | [设计素材库](design-library/README.md) · [素材目录](design-library/INDEX.md) · [灵感站清单](#个人网站与作品集视觉参考2026-10-13) |
| 第 2 层：带源码区块与整站模板 | 复用成熟布局结构与实现做法（付费源码只借做法重写，不整段复制进公开站） | ReactBits Pro 158 个页面区块（21 类）＋ 101 个 Tailwind 组件 ＋ 10 套整站模板（`ai-app` / `ai-saas` / `saas` / `minimal` / `agency` / `finance` / `security` / `shader` / `wireframe` / `8-bit`） | [库外参考：ReactBits](design-library/references.md#带源码的区块与整站模板reactbits-preview--reactbits-templates) |
| 第 3 层：动效与微交互 | 给关键按钮、上传、菜单、出场效果加交互质感 | **Motion by DesignBookmark**（微交互控件＋一键复制 Claude/Codex 提示词）＋ **Motion Prompt**（168 个开源动效，MIT）＋ Apple 风格动效提示词线索 | [库外参考：动效与微交互](design-library/references.md#动效与微交互) |

**动工前校准**：参考选好、代码还没写时，先用 [TasteLab](tools/tastelab/README.md) 把草图、文案、动效发到本地画布，人批改完再写生产代码。

### TasteLab 画布批改（2026-12-18）

- **内容**：[TasteLab 使用说明](tools/tastelab/README.md)（安装、Claude Code / Codex / Antigravity 接入、多会话共享、提示词）。
- **项目**：[PostHog/tastelab](https://github.com/PostHog/tastelab)。
- **用途**：AI 写生产代码前，先把 HTML 草图、文案变体、选择题发到本地网页画布；人在图上打分、点字改、画板画，结构化反馈回给 AI 再动工。
- **衔接**：方向未定的新页面、改版换骨、文案、动效选型时用；已跑起来的页面修细节，直接真浏览器截图更快。
- **来源**：2026-12-17 资讯日报第 7 条，2026-12-18 用户要求沉淀进前端工作流并安装到本机。
- **状态**：v0.1.0 已装到本机并接入三个 Agent，MCP 握手实测通过；尚未在真实项目中跑完整一轮批改。

### 个人设计素材库

**名称**：个人设计素材库

**作用**：给 AI 提供 701 份设计参考，涵盖页面提示词、项目链接和背景素材，帮助选择版式与视觉方向，并适配当前网页。

**链接**：[前端设计参考库](design-library/README.md)

设计库的 701 份是混合参考资料，不是 701 份现成源码；具体交付类型与源码快照见设计库说明。

### Motion by DesignBookmark（2026-12-09）

- **链接**：[Motion by DesignBookmark](https://designbookmark.com/motion)
- **用途**：给 Vibe Coding / AI 编程补充高频微交互控件动效（如 `File drop` 文件拖放、`Command button` 指令按钮、`Morph island` 灵动岛、`Goo menu` 流体菜单、AI 流式/思考状态等）。
- **特点**：支持浏览器在线交互预览，每个组件直接提供 **`Claude`**、**`Codex`** 专用提示词复制按钮与 **`Copy code`**，复制提示词给 AI Agent 即可贴合当前项目的配色、字体与圆角实现同类动效。
- **来源**：微信视频号「AkringAI · 合集 VibeCoding 第 65 集」，2026-12-09 用户要求归档保存。
- **状态**：已核验官网链接可直开，同步记入[库外参考](design-library/references.md#动效与微交互)；尚未在真实项目中逐项实测落地效果。

### 个人网站与作品集视觉参考（2026-10-13）

**用途**：制作个人网站或作品集时，查找模板、案例与视觉设计灵感。

| 网站 | 用户提供的说明 | 链接 |
| --- | --- | --- |
| Framer | 作品集模板 | [Framer 作品集模板](https://www.framer.com/marketplace/templates/category/portfolio/) |
| Curated | 作品集灵感 | [Curated 作品集灵感](https://curated.design/inspiration/portfolio/) |
| Landing Love | 作品集案例 | [Landing Love 作品集案例](https://www.landing.love/categories/portfolio/) |
| Godly | 网页设计灵感 | [Godly 网页设计灵感](https://godly.website/) |

**收录状态**：按用户提供的名称、链接与用途记录；具体模板和案例的实现效果尚未逐项验证。

### Apple 风格动效设计提示词

- **作者**：@0xCodila。
- **原帖**：[Apple 风格动效设计提示词](https://x.com/0xcodila/status/2104709584954839429)。
- **用户提供的链接**：https://x.com/0xcodila/status/2104709584954839429?s=46
- **收藏日期**：2026-09-30。
- **用途分类**：UI 前端 → 动效设计。
- **分类依据**：2026-10-13 查到与原帖 ID 一致的[搜索收录页面](https://x.com/0xCodila/status/2104709584954839429/photo/1)，摘要介绍了用于生成 Apple 风格动效设计的提示词；据此归类。
- **收藏缘由**：用户评价“这个提示词也不错”，要求保存在个人开发工作台。
- **状态**：已保存链接并按可核实用途归类；原帖全文仍无法直接读取，完整提示词待补齐，未记录实测效果。

### 待购课程：Design Engineer Notes（2026-11-02）

- **作者**：伊恩（@ianneo_ai，产品设计师，[个人网站](https://ianneo.xyz/)）。
- **原帖**：[早鸟进展帖](https://x.com/ianneo_ai/status/2116879739457814545)，引用[课程介绍长文《用 AI 做出不廉价的界面：我的新课早鸟开放》](https://x.com/i/status/2116478238239441368)。
- **用户提供的链接**：https://x.com/ianneo_ai/status/2116879739457814545?s=46
- **内容**：知识付费课程，主张“判断归你，执行归 AI”。四块内容：审美判断（看出界面哪里廉价并说清原因）、实战场景、审美 Skill（把判断装进 AI）、设计参考库。
- **价格与购买方式**（原帖所述，2026-11-02）：早鸟 ¥99 一次买断，后续更新免费；每更新一批涨价一次。加微信 ianneoxyz 备注“早鸟”购买。帖子称已有近 50 人加入。
- **收藏缘由**：用户对 UI 设计课程感兴趣，暂不购买，记录备查，需要时再买。
- **状态**：未购买；价格会随更新上涨，购买前需重新确认。

## 开发工具

### Framesbase 素材管理工具

[使用说明](tools/framesbase/README.md)：已有的素材采集、预览与源码处理、索引检索和校验脚本。

### 微信本地消息读取方案

- **内容**：[收录说明](tools/wechat-local-messages/README.md) · [完整原文](tools/wechat-local-messages/original.txt)。
- **用途**：参考在自己的 Mac 上读取微信本地数据、解码查询，并封装为 MCP 工具接入 Hermes 的方案。
- **收录依据**：用户于 2026-10-13 明确要求完整保存，并提供正文。
- **状态**：按用户粘贴内容原样保存，包含 MCP、Hermes 续篇；本次仅收录，未执行或独立验证方案。

### 2026-09-30｜X 工具线索（名称待补充）

- **原帖**：https://x.com/fhwofjow51260/status/2104904784637739452
- **用户提供的链接**：https://x.com/fhwofjow51260/status/2104904784637739452?s=46
- **收藏要求**：放入个人开发工具收藏，与 UI 设计库保存在同一个工作台。
- **名称与用途**：待读取原帖正文后补充，暂不推断具体工具。
- **状态**：已保存链接；本次无法读取原帖正文，也未找到可核对该帖子编号的公开转载，尚未核验项目地址或实测工具。
