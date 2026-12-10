# monorepo
The monorepo for all personal projects.

## Project skills

研发流程 skill 存放在 `dev-endtoend/skills/`，通过符号链接暴露为项目技能，Agent 工具启动时会自动加载：

- `.agents/skills/`：DeepSeek Harness 及采用 `.agents/skills` 约定的 Agent 工具
- `.claude/skills/`：Claude Code

两个目录中的条目都是指向 `dev-endtoend/skills/<name>` 的相对符号链接，只维护源目录这一份内容。新增 skill 时：

```bash
ln -s ../../dev-endtoend/skills/<name> .agents/skills/<name>
ln -s ../../dev-endtoend/skills/<name> .claude/skills/<name>
```
