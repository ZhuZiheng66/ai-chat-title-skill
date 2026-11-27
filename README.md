# ai-chat-title-skill

> 让你的 AI 侧边栏告别满屏英文默认标题，自动规范为清爽统一的 **`MMDD | 类型 | 主题`** 中文格式。

由 [ZhuZiheng66](https://github.com/ZhuZiheng66) 整理开源。适用于 **Antigravity**、**Codex**、**Claude Code** 等支持 Skill 或全局规则文件的 AI 助手。

---

## 为什么做这个小 Skill？

日常用 AI 写代码、做科研、整理资料，侧边栏很快就会堆满系统自动生成的英文长标题，找前两天的对话全靠翻和猜。

装上这个不到 100 行的极简 Skill 后，左侧对话列表会变成这样：

| 整理前（默认杂乱标题） | 整理后（`MMDD \| 类型 \| 主题`） |
| :--- | :--- |
| `GitHub Plugin Search` | `1127 \| 探索 \| 汉化插件与工具链优化` |
| `Fix Login Token Bug` | `1126 \| 修复 \| 登录态刷新失效排查` |
| `Website Deployment Plan` | `1125 \| 发布 \| 个人网站云端部署与域名上线` |
| `帮我看看这个代码` | `1124 \| 学习 \| C语言折半查找实验代码编写` |

---

## 核心特性

- **按创建时间精确标日期**：强制读取对话 `createTime` 并按 `Asia/Shanghai` 转成 `MMDD`，绝不用最后更新时间混充；
- **10 类极简标准标签**：`学习 / 科研 / 开发 / 修复 / 优化 / 设计 / 文档 / 发布 / 探索 / 复盘`，一眼分清性质；
- **具体名词，拒绝废话**：主题控制在 6～15 个汉字，禁用“讨论 / 问题 / 代码”等模糊词；
- **新对话自动改 + 历史对话一键批量整理**：只改标题，绝不误动你的项目归属、置顶或归档状态。

---

## 快速安装（任选一种）

### 方式 1：Antigravity / 支持 Skill 目录的 AI 工具
将本仓库克隆到你的全局 Skills 目录即可生效：

```bash
# Windows (PowerShell)
git clone https://github.com/ZhuZiheng66/ai-chat-title-skill.git "$env:USERPROFILE\.gemini\config\skills\ai-chat-title-skill"

# macOS / Linux
git clone https://github.com/ZhuZiheng66/ai-chat-title-skill.git ~/.gemini/config/skills/ai-chat-title-skill
```

> 想要每个新对话都**自动**触发，只需在你的全局规则文件（如 `GEMINI.md`、`AGENTS.md` 或 `CLAUDE.md`）里补一句：
> `每个新对话明确核心任务后，遵循 ai-chat-title-skill 规范，将当前对话标题更新为「MMDD | 类型 | 主题」。`

### 方式 2：直接喂给你的 AI（零配置）
把本仓库里的 [`SKILL.md`](./SKILL.md) 内容复制发给你的 AI，说一句：
> “以后都按这个规范帮我自动起中文对话标题，现在先把我左侧的旧对话都整理一遍。”

---

## 许可协议

[MIT License](./LICENSE) © ZhuZiheng66
