# dev-workflow

用于 Codex 的开发工作流 Skill，支持项目蓝图规划、按任务接力开发、增量变更和进度归档。

## 安装

```sh
git clone https://github.com/wzuu/dev-workflow.git "${CODEX_HOME:-$HOME/.codex}/skills/dev-workflow"
```

在 Codex 中使用以下指令调用对应阶段。

- `$dev-workflow 启动新项目规划`
- `$dev-workflow 执行 Task 3`
- `$dev-workflow 按增量流程修复这个 Bug`
- `$dev-workflow 整理当前进度账本`

入口与四阶段规程见 [SKILL.md](SKILL.md)。本项目采用 [MIT 许可证](LICENSE)。
