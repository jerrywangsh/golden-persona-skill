# 黄金人设 · Golden Persona

把人物访谈整理成一份有据可查、可持续更新的黄金人设档案。这个中文 Agent Skill 适合做访谈提纲、现场追问、访后补访，以及从逐字稿、问卷和本人表达样本生成档案。

## 它能做什么

- **访谈前**：梳理主问和优先追问，标出每组问题要采集什么。
- **访谈后**：提炼定位、人物故事、业务与客群、观点、方法论和愿景。关键结论附时间码或材料出处。
- **更新档案**：口径更正时同步更新相应段落、引用和素材索引。公开用途按授权范围选材。

## 安装

- **Codex**：把整个 `golden-persona/` 复制到 `~/.agents/skills/`。如果只给某个项目使用，放到该项目的 `.agents/skills/`。在 Codex 中可以用 `$golden-persona` 调用。[Codex 官方说明](https://learn.chatgpt.com/docs/build-skills#where-codex-loads-local-skills)
- **Claude**：下载 [golden-persona.zip](https://github.com/jerrywangsh/golden-persona-skill/releases/latest/download/golden-persona.zip)，在 **Customize → Skills** 中上传。如果账户没有上传选项，检查是否启用了自定义技能权限。[Claude 官方说明](https://support.claude.com/en/articles/12512180-use-skills-in-claude)
- **支持 Agent Skills 的其他工具**：按该工具的方式导入 `golden-persona/`，保留文件夹结构。

## 快速开始

**准备访谈**

> 使用 golden-persona，为一位从研发转做创业的受访者准备深访提纲，附每组问题的采集目的和优先追问。

**整理逐字稿**

> 使用 golden-persona，根据这份逐字稿生成内部黄金人设。关键结论附时间码，把缺证据、数字冲突和公开范围待确认的内容列到文末。

## 文件结构

| 文件 | 用途 |
|---|---|
| [SKILL.md](golden-persona/SKILL.md) | 入口、任务分流和交付规则 |
| [访谈提纲](golden-persona/references/interview-guide.md) | 访前准备、现场追问、访后补访 |
| [成稿指南](golden-persona/references/editorial-guide.md) | 素材索引、档案结构和核对规则 |
| [虚构示例](golden-persona/examples/transcript-to-profile.md) | 展示从逐字稿到成稿的过程及三个验证用例 |

仓库的示例使用虚构人物与数据。使用时请提供自己的访谈材料，并标明档案供内部参考或公开使用。

## 使用许可

本 Skill 可免费下载、安装并用于非商业用途。再分发、公开发布修改版或商用须另行授权。详见[使用许可](LICENSE.md)。
