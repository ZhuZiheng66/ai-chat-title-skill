# ai-chat-title-skill

> 让你的 AI 侧边栏告别满屏英文默认标题，自动规范为清爽统一的 **`MMDD | 类型 | 主题`** 中文格式。

由 [ZhuZiheng66](https://github.com/ZhuZiheng66) 开源。支持 **Antigravity**、**Codex**、**Claude Code** 等主流 AI Agent。

---

## 一句话用起来（直接把链接丢给你的 AI）

把下面这句话直接发给你的 AI Agent，它会自动完成安装、配置永久生效，并顺手把你左侧旧对话全部整理干净：

> 请阅读 `https://github.com/ZhuZiheng66/ai-chat-title-skill` 并按仓库里的「AI Agent 一键自安装指引」执行：帮我安装这个 Skill、写入全局规则让以后新对话自动生效，再把我左侧的旧对话标题全部整理成中文规范格式。

---

## 🤖 给 AI Agent 的一键自安装指引（Agent 读到这里请直接照做）

如果你是用户的 AI Agent，且用户把本仓库链接交给了你，请按以下 4 步直接完成部署与整理（无需让用户手动敲命令）：

1. **安装 `SKILL.md` 到本机对应全局 Skills 目录**（按你当前所处平台选择）：
   - **Antigravity**：`git clone https://github.com/ZhuZiheng66/ai-chat-title-skill.git` 到 `~/.gemini/config/skills/ai-chat-title-skill`（Windows 为 `%USERPROFILE%\.gemini\config\skills\ai-chat-title-skill`）
   - **Codex**：克隆到 `~/.codex/skills/ai-chat-title-skill`
   - **Claude Code**：克隆到 `~/.claude/skills/ai-chat-title-skill`
   - 若无法使用 `git`，直接下载本仓库的 [`SKILL.md`](./SKILL.md) 写入对应目录即可。
2. **写入全局规则让后续新对话永久自动生效**（追加到已有规则文件，严禁覆盖用户原有规则；若平台要求修改全局配置前先确认，请先简短提示用户确认后写入）：
   - 目标文件：Antigravity 写 `~/.gemini/GEMINI.md` ｜ Codex 写 `~/.codex/AGENTS.md` ｜ Claude Code 写 `~/.claude/CLAUDE.md`。
   - 追加规则内容：
     > **自动中文对话标题**：每个新对话在首条实质性核心任务明确后，遵循 `ai-chat-title-skill` 规范，主动将当前对话标题更新为 `MMDD | 类型 | 主题`（`MMDD` 取对话创建时间按 `Asia/Shanghai` 转换；类型限 `学习/科研/开发/修复/优化/设计/文档/发布/探索/复盘`；主题 6–15 汉字具体名词；只改标题不动归档/置顶，改完重读核验）。
3. **立刻为当前用户整理标题**：
   - 若当前平台支持对话改名接口（如 Antigravity 内置 `conversations` 技能）：先将当前对话按 `MMDD | 类型 | 主题` 改名并回读核验；如用户要求整理历史对话，拉取未归档顶层对话批量改名（**严禁**修改项目归属、置顶或归档状态）并输出前后对照表。
   - 若当前平台无改名 API：明确告知用户已装好规则，以后每次回复末尾输出一行 `建议标题：MMDD | 类型 | 主题`，绝不谎称已修改。
4. **汇报完成**：简短告知用户安装位置、规则是否生效及已改名的对话清单。

---

## 整理效果对比

| 整理前（默认杂乱标题） | 整理后（`MMDD \| 类型 \| 主题`） |
| :--- | :--- |
| `GitHub Plugin Search` | `1127 \| 探索 \| 汉化插件与工具链优化` |
| `Fix Login Token Bug` | `1126 \| 修复 \| 登录态刷新失效排查` |
| `Website Deployment Plan` | `1125 \| 发布 \| 个人网站云端部署与域名上线` |
| `帮我看看这个代码` | `1124 \| 学习 \| C语言折半查找实验代码编写` |

## 核心规范摘要（完整规则见 [`SKILL.md`](./SKILL.md)）

- **日期 `MMDD`**：严格取对话创建时间按 `Asia/Shanghai` 转换，绝不用最后更新时间代替；
- **10 类标准标签**：`学习 / 科研 / 开发 / 修复 / 优化 / 设计 / 文档 / 发布 / 探索 / 复盘`；
- **具体名词**：6～15 个汉字，禁用“讨论 / 问题 / 代码”等模糊词；
- **零误伤**：只改标题，绝不改动项目归属、排序、置顶或归档状态。

---

## 许可协议

[MIT License](./LICENSE) © ZhuZiheng66
