# AIChats

**在 Chrome 侧边栏中集中使用多个 AI 聊天网站** — 在站点间快速切换、直接发送消息，或右键选中文本问 AI，内置智能快捷提示提升效率。

[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](../../LICENSE)
[![Users](https://img.shields.io/chrome-web-store/users/bflhgadnamnmpcpjhgcimnioelhbacpd?logo=googlechrome&logoColor=white)](https://chromewebstore.google.com/detail/bflhgadnamnmpcpjhgcimnioelhbacpd)
[![Version](https://img.shields.io/chrome-web-store/v/bflhgadnamnmpcpjhgcimnioelhbacpd?logo=googlechrome&logoColor=white)](https://chromewebstore.google.com/detail/bflhgadnamnmpcpjhgcimnioelhbacpd)
[![GitHub stars](https://img.shields.io/github/stars/syeplz/AIChats?style=social)](https://github.com/syeplz/AIChats)
[![GitHub last commit](https://img.shields.io/github/last-commit/syeplz/AIChats)](https://github.com/syeplz/AIChats/commits)

> **其他语言:** [English](../../README.md)

---

## 功能特性

### 侧栏模式
在 Chrome 侧栏中打开 AI 聊天，通过下拉菜单在站点间快速切换。“在标签页打开”按钮可在新标签页打开当前站点，GitHub 按钮可跳转到项目仓库。无需管理多个标签页。

**会话驻留（Keep-alive）** — 切换聊天站从不重新加载页面。每个访问过的站点都会在后台保持存活，草稿和对话在切换后依然保留，切回时秒开。

### 会话收藏
跨聊天站收藏任意 AI 会话，方便日后回访。正在查看某条对话时，点击「新建会话」右侧的星标即可收藏（首页、新会话页和登录页不是真实会话，星标会置为不可用）；已收藏的会话星标为实心高亮，再次点击取消收藏。

点击书签按钮打开「收藏的会话」弹窗：可搜索、行内修改标题（默认取网页标题，自动生成的标题不合意时可改成更清晰的名称）、在新标签页打开而不关闭弹窗、删除单条或清空全部。点击某条收藏会关闭弹窗，并在侧栏中切回对应聊天站打开该收藏链接——与「新建会话」按钮同样的机制，只是目标链接换成收藏的会话地址。收藏保存在本地 `chrome.storage.local`（会话链接、标题、站点信息和时间戳），浏览器重启后依然有效；若原站点已被移除，会尝试按同源匹配现有站点，否则在新标签页打开。

### 右键发送
在任意网页选中文本，右键打开 **用选中文本问 AI** 菜单，选择某个快捷提示、**直接发送选中文本** 或 **翻译选中文本**。侧边栏会立即打开当前聊天并发送选中的内容（提示词是否自动发送取决于其设置）。

### 快捷提示
预设模板化提示词，自动填充当前页面上下文。支持 `{url}`、`{title}`、`{clipboard}` 和 `{html}` 变量 — 点击芯片即可将处理后的提示复制到剪贴板。当聊天站点开启了脚本注入时，提示还会自动填充到聊天输入框，并可选择自动提交。提示填充进输入框后，扩展会自动恢复剪贴板为你的原始内容，因此含 `{clipboard}` 的提示始终读取的是你自己复制的内容——绝不会是上一次生成的提示（快照仅存于 session 内存，浏览器重启即清除）。

### 手动提示
侧栏中的悬浮按钮（可拖动到面板任意位置，位置会被记住）会打开一个编写弹窗，用于临时编写一次性提示词。输入或粘贴内容后可直接发送到当前聊天；`{url}`、`{title}`、`{clipboard}`、`{html}` 变量胶囊可插入到光标处。按 **Ctrl/Cmd + Enter**（或点击发送按钮）即可填充聊天并自动提交。弹窗还内置最近提示词的可搜索历史（最多 30 条）：点击条目回填到编辑框、悬停可删除某条，或在列表末尾一键清空全部。未发送直接关闭会保留草稿，发送成功则清空编辑框。

### 灵活定制
- 添加任意 AI 聊天网站，或从 **10 个预配置模板**中选择常用的 AI 聊天站点
- 自由排序、启用/禁用站点
- 每个站点可独立配置脚本注入和回车提交行为
- 创建自定义快捷提示模板
- 每个提示可独立配置填充输入和自动提交行为
- 站点图标自动检测

### 内置提示
7 个开箱即用的提示模板：

| 提示 | 说明 |
|---|---|
| 分析网页 | 全面的网页分析，结构化输出 |
| 分析剪贴板 | 自适应剪贴板分析，支持短内容和长内容 |
| 翻译剪贴板 | 将剪贴板内容翻译为目标语言 |
| 诊断 | 结构化的技术问题诊断 |
| 润&英 | 润色中文文本并生成英文版本 |
| 回复 | 根据剪贴板内容草拟回复 |
| 回复 plus | 增强版回复助手，支持配置 |

### 主题
深色（默认）、浅色、跟随系统。

### 多语言
支持简体中文和 English，运行时一键切换。

---

## 安装

### 从 Chrome 网上应用店
[从 Chrome 网上应用店安装](https://chromewebstore.google.com/detail/bflhgadnamnmpcpjhgcimnioelhbacpd)

### 手动安装（开发者模式）
1. 下载或克隆本仓库：
   ```bash
   git clone https://github.com/syeplz/AIChats.git
   ```
2. 打开 Chrome，访问 `chrome://extensions`
3. 开启右上角的 **开发者模式**
4. 点击 **加载已解压的扩展程序**
5. 选择 `AIChats` 文件夹

---

## 使用方法

1. 点击 Chrome 工具栏中的 AIChats 图标打开侧栏
2. 使用下拉菜单切换 AI 聊天站点 — 切换时对话会保留，无需重新加载
3. 使用快捷提示芯片一键复制处理后的提示到剪贴板（支持的站点会自动填充到聊天输入框）
4. 点击悬浮的铅笔按钮编写一次性提示词，按 **Ctrl/Cmd + Enter** 发送给当前聊天
5. 在任意网页选中文本，右键选择 **用选中文本问 AI** 直接发送给当前聊天
6. 点击 ★ 按钮收藏（或取消收藏）当前会话；点击书签按钮打开收藏列表，可修改标题或一键跳转回已收藏的会话
7. 点击 ↗ 按钮在整页宽度的浏览器标签页中打开当前站点
8. 右键点击图标 → **选项**，自定义站点、提示和主题

---

## 常见问题

### 某个聊天站点在侧栏里打不开

有些站点只有在登录后才允许被嵌入显示，而它们的登录流程会跳到扩展无权嵌入的域名。这时侧栏顶部会出现一条提示：

> 此站点可能需要在标签页中登录后才能显示 — **在标签页打开** · **刷新**

按以下顺序排查：

1. **点击「在标签页打开」**，在那里完成登录。如果标签页里能正常使用，说明只是侧栏缺少登录态。
2. **回到侧栏点「刷新」**。之前的对话会被恢复，不会被丢弃。
3. **如果标签页里也打不开**，那是网络或站点自身的问题，与本扩展无关。
4. **如果标签页里已登录、侧栏仍显示未登录**，说明该站点把会话存放在分区 Cookie（`Partitioned`）里。Chrome 以顶层站点作为该 Cookie 的键，被嵌入的副本读不到它 —— 这份会话无法由本扩展共享。

如果页面一直空白、提示条也没有出现，请先在标签页打开该站点，确认它本身是否可以访问。

---

## 更新日志

版本历史见 [CHANGELOG.md](../../CHANGELOG.md)。

---

## 截图

| 侧栏 |
|---|
| ![侧栏](../../assets/zh/sidebar.png) |

---

## 隐私

AIChats **不会**收集、存储或传输任何个人数据。所有数据通过 `chrome.storage.local` 存储在本地。详见 [PRIVACY.md](../../PRIVACY.md)。

---

## 许可证

[MIT](../../LICENSE)

---

## 贡献

欢迎贡献！请提交 [Issue](https://github.com/syeplz/AIChats/issues) 或 Pull Request。
