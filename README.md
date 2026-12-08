# dev-flow skill

开发流水线编排：一条命令走完「需求→方案→实现→审查→真机验证→提交」或「bug 定位→修复→回归→提交」，负责阶段推进、两处闸门、状态文件与断点续跑。

## 加载与维护

- opencode 通过符号链接 `~/.config/opencode/skills/dev-flow -> ~/Projects/dev-flow-skill` 加载本仓的 `SKILL.md`。
- 维护：直接改本仓 `SKILL.md` 后 commit；配置目录只是链接，不自持副本。
- 与 `opencode-config` 的关系：`bootstrap.sh` 建链接，`sync-in.sh` 把配置目录内容反向同步回仓（不含 skills 本体）。
