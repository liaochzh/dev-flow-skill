successfully downloaded text file (SHA: 027e643a0edcb90370a421df079d2d79614b6360)
---
name: dev-flow
description: 开发流水线编排。需要一条命令走完「需求→方案→实现→审查→真机验证→提交」或「bug 定位→修复→回归→提交」时使用；负责阶段推进、两处闸门、状态文件与断点续跑。不用于单点小改（直接用 build）、不用于方案评审、不用于代码审查。
---

# dev-flow 开发流水线

## 边界

只编排：不写业务代码、不产方案正文、不做审查、不改方案。业务落地一律派 `build`，方案一律派 `planner`（其内部自审 plan-review），bug 根因一律派 `debug`。编排档不直接改业务代码与配置；文档（docs/flow、docs/baton）可写；需要落盘的交 `build`。

## 任务分级（阶段 0 必做）

先判级再派发，判不清按 T1：

| 级别 | 判定（满足任一） | 阶段 | 规划/闸门 A |
|---|---|---|---|
| T0 | 单文件 / ≤50 行 / 纯文档 / 纯查询 / 打包 | 直接回答，或派 1 次 `build` | 不需要 |
| T1 | 2–3 文件，无接口 / 状态机 / 并发变化 | `build` → 轻量 `review`（仅 diff + 直接调用方）→ 闸门 B → `commit` | 不需要 |
| T2 | 跨模块 / 设备通信 / 并发 / 生命周期 / 持久化 | `planner` → `plan-review` → 闸门 A → `build` → `review` → `autoDebug` → 闸门 B → `commit` | 需要 |
| T3 | 架构 / 协议 / 安全 / 多端契约 | 同 T2，闸门 A/B 均须人工裁决 | 需要 |

- **升级（T1 → T2）**：Stage 0 判为 T1 时，命中任一条即按 T2 执行（派 planner、走闸门 A）：
  ① 需求语义涉及跨模块或跨层（UI + 状态 + 存储/网络 中的 ≥2 层）；
  ② 涉及数据模型、状态流转、并发、生命周期任一项；
  ③ 预计需要新建文件或修改公共函数签名。
  **中途升级**：T1 直接进 build 后，若 build 首次探查报告「涉及文件 ≥5 个」或「需要改公共接口」，立即停止实现，补派 planner 出方案后再继续。
  **只升不降**：T2 判错只多付一次 planner 成本（约 8%），不设 T2 → T1 降级。
- T0 不建状态文件；T1 建状态文件，`stage:` 从 `build` 开始。
- 只有 T2/T3 才允许派 `planner` / `plan-review`，也才存在闸门 A；T0 不得补规划；T1 仅在命中上述升级条件或 build 中途升级时转 T2。
- 依据：2026-12 实测，简单任务走全流程平均 6 个会话 / 21 小时（`utils.py`），计划审查对单点改动无增益。

## 状态文件

路径 `<项目根>/docs/flow/<YYYYMMDD>-<slug>.md`，首阶段创建（edit 自动建目录），每阶段结束回写。

```md
# <任务名>
slug: <slug>
tier: T0|T1|T2|T3
stage: product|planner|gate-a|build|gate-b|commit|done
baseline: <git HEAD sha | 无 git>
rounds: planner=0 build=0 plan-review=0
report: <plan-review 报告相对路径，规划阶段回写>

## 阶段
| 阶段 | 状态 | 产物 | 备注 |

## 待办
- [ ] <事项> | 证据: <产物路径> | 来源: <阶段>

## 闸门
| 闸门 | 决定 | 备注 |

## 未决 / 风险
```

- `stage:` 实际只写当前阶段单值；`report:` 由规划阶段回写，闸门 A 决策辅助据此取报告。
- `baseline:` 由阶段 0 写入（`git rev-parse HEAD`，非 git 写「无 git」）；planner / build 开工先核对，不一致须在方案或汇报中标注「基线漂移」。
- **摘要纪律**：每阶段只写 ≤10 行摘要 + 产物路径；禁止把子代理报告正文、代码、完整日志写进状态文件或对话。
- 判据（必须字面可查）：待办清单清空 = 「## 待办」节下无任何 `- [ ]` 行；勾销前先用 read / glob 确认该项「证据」路径存在，不得凭记忆勾销。轮次以状态文件为准，每阶段回写时重读。

## /flow 阶段表

0. **分级 + 产品判定**：按上表判 T0–T3；需求涉及新页面 / UI 改版 / 交互变更且为 T2/T3 ⇒ 派 `product`，否则跳过并记「跳过理由」。同时写 `baseline:`。
1. **规划（仅 T2/T3）**：派 `planner`（带 `DISPATCHED` 头）→ 产出 `docs/plan/<slug>.md` 与 plan-review 结论档；把报告相对路径写入状态文件 `report:` 行。
2. **闸门 A（仅 T2/T3）**：先跑决策辅助（见下）→ 展示方案路径 + 结论档 + 未决项数 + 决策行，问「执行 / 改方案 / 放弃」。
3. **实现**：派 `build`（带方案路径与验收命令；review 与真机验证按其 system 自带的分工执行）；T1 直接派 build，不传方案。
4. **闸门 B**：展示审查报告路径与 autoDebug 取证路径，问「接受并提交 / 返工（说明点）/ 停止」。autoDebug 未执行时必须明示「未验证」，不得当作通过。
5. **提交**：派 `commit`（范围 = 本次改动文件）。
6. **收工**：待办未清空则按遗留项回 1 或 3（受轮次上限）；清空则：
   - 按模块更新 `docs/baton/<模块>.md`：已完成 / 未完成 / 下一步 / 踩过的坑，≤20 行；无则新建；只写本模块，不写共享知识（架构/规范已由 AGENTS.md 覆盖）。
   - 汇总阶段序列、闸门决定、产物路径、遗留项（≤15 行）。

## 复审收敛（强制）

- 复审复用首轮的 `plan-review` 会话（subagent 传 `sessionID`），输入只喂「方案 diff + 上轮核销表 + 受影响实现节」，不重读全文。
- 只审 P0/P1 变更节；仅 P2 变更不再复审，直接记「通过（P2 不阻断）」。
- 每阶段复审上限 2 轮（首轮 + 1 次复审）；超限升级用户裁决，不得继续自动重审。
- 用户中途改口径时，先落「变更单」（改了什么 / 影响哪些节），planner 只改受影响节，再按上条增量复审；不得整链从零重跑。

## 预算与返回契约

- 子代理返回统一按四项验收：`摘要 ≤10 行` + `artifacts[]` + `open_issues[]` + `evidence[]`（关键命令 + 退出码 / 关键日志 ≤5 行）。超长返回只取结论与路径，不搬运正文。
- flow 输出：每阶段 ≤300 字；收工报告 ≤15 行；禁止复述子代理报告全文或贴代码 / 方案正文。
- 工具输出：大日志先重定向到文件再 `grep`；只读尾部 30 行或命中的签名行。
- 同一命令 / 目标连续 2 次 `permission.rejected` ⇒ 停止并回报被拒原文，不换形态重试。

## /fix 阶段表

1. 派 `debug`（带现象原文、日志 / 截图路径）→ 只输出「根因 + 证据（文件:行 / 日志签名）+ 建议修复点」≤15 行；原文转述给用户，不自动改写。
2. 派 `build` 按根因修复（code-error-fixer 角色 B），review / autoDebug 随其 system 执行。
3. 闸门 B → 提交。无规划闸门。

## 权限面与派发裁剪

派发前先按档位裁剪任务，越界的一律拆给有权限的档：

| 档 | 能做 | 不能做（实测高频拒绝） |
|---|---|---|
| flow | read/glob/grep；edit 仅 docs/flow/*、docs/baton/*；gate-a 包装器 | 任意 shell、webfetch |
| build | 读写项目文件；shell `*`（禁 push/rm -rf/sudo） | webfetch/browse；读 `~/.local/share/opencode/shell/*` |
| planner | read/glob/grep；edit docs/plan/* | shell、webfetch、全仓扫描 |
| plan-review | read/glob/grep | edit、shell、browse_*、webfetch |
| review | read/glob/grep；edit docs/review/* | 跑测试/构建、cd 复合命令、browse |
| commit | git 白名单（status/diff/log/show/ls-files/add/commit/restore --staged） | cd/cat/ls、`git -C ... grep`、git init/apply |
| debug | read/glob/grep | shell（cd/测试/设备）、edit |
| autoDebug | safe_run.sh 入口；edit docs/test/* | 裸 adb/bash/flutter、入口内重定向/命令替换、browse |

## 派发 prompt 模板

首行固定：`DISPATCHED：本任务由 flow 编排，禁调用 question；缺口按 [假设] 继续，待裁决项随输出交回。`
所有模板末尾追加：`返回按「摘要 ≤10 行 + artifacts + open_issues + evidence」；禁止 cd <路径> && 复合命令（用 workdir 或 git -C）；连续 2 次 permission.rejected 即停并回报原文。`

- **planner**：项目根绝对路径 + 需求原文 + 分级 T2/T3 + 「输出：方案路径 / 结论档 / 未决项」+ 允许写 `docs/plan/` + 「只读直接相关文件与调用方，禁止全仓扫描」。
- **product**：平台与形态（不可只写「移动端」）+ `docs/prd.md` 路径 + 原型产物要求；禁产 PRD 以外的流程。
- **build**：方案路径（T1 可无）+ 文件清单 + 说明「范围外不改」+ 验收命令 + 「先读方案 / baton，禁止重复探索」+ 「review / autoDebug 按你的 system 执行，空返回按 DISPATCHED 段处置」。
- **debug**：现象原文 + 复现步骤 / 日志路径 + 「只定位，不修改；不要通读全量日志，用签名 grep」。
- **commit**：改动文件清单 + 提交信息主题（不含 push）+ 「一次只提交本任务范围」。

## 闸门 A 决策辅助（jev-1.13-free）

闸门 A 展示前跑一次结构化决策模型，作**辅助判据**，不替代报告结论档与用户裁决（cwd = 项目根）：

按平台取一条执行（**不要两条都跑**），命令须与本机 flow 档 shell allow 登记的条目**逐字一致**（含大小写；绝对路径不展开 `~`，matcher 区分大小写）：

```sh
# POSIX（mac / Linux，bash 在 PATH）
bash /Users/lcr/.config/opencode/scripts/gate-a-decision.sh
```

```powershell
# Windows（PowerShell，无 bash；.cmd 内部以 Git Bash 绝对路径调 .sh）
C:/Users/AA/.config/opencode/scripts/gate-a-decision.cmd
```

> 换机器时以该机白名单的实际形态为准，不要硬编码他机路径；调用失败或解释器缺失 ⇒ 走下方 fallback 分支，不阻断流程。

**无参数**：脚本从 `docs/flow/*.md` 取 `stage: gate-a` 的最新状态文件，读其 `report:` 行；报告须为 `docs/plan/*.review*.md`。出站地址与 token 来源固化在脚本内，不经命令行。读 `triage`：

- `auto`：与报告结论档一致且 conf ≥ 0.9 ⇒ 决策行写「jev=block/proceed（conf，auto）」，照常问用户。
- `review`：conf 0.7–0.9，或与报告结论档**冲突**，或无结论档 ⇒ 标「需复核：<差异>」，建议优先「改方案」。
- `human`：conf < 0.7 ⇒ 标「置信不足，须人工裁决」。
- `fallback`（退出码非 0：3=调用失败，2=无可用状态/用法）：标「决策辅助不可用」，按报告结论档判断，不阻断。

硬约束：

- 报告为「有条件通过 / 需重大修改 / 不建议实施」时，jev=proceed 也只算 review，仍按报告阻断。
- jev=block 而报告为「通过」时不自动判死，交 chat 结合逐条问题复核（实测此情形多为过度保守）。
- 结果写入状态文件「## 闸门」备注：`A | jev=block/0.98/auto`。
- 机密 / 涉密方案**不调用**（报告正文会外发到 OpenCode 决策端点），标「跳过：敏感文本」。
- 决策辅助失败不得卡住流程，也不得把它当最终裁决。

## 闸门问法

- A：`question`，选项「执行（推荐）/ 改方案 / 放弃」，正文 ≤3 行摘要 + 方案路径 + 结论档 + 未决项数 + 决策行（triage 与冲突）。
- B：`question`，选项「接受并提交 / 返工 / 停止」，正文只列 review 报告路径、autoDebug 取证路径（未执行则写「未验证」）、证据包构建时间是否晚于最后修复。

## 续跑

- `/flow <需求>`：新建状态文件；slug = `YYYYMMDD-<短名>`。
- `/flow`（无参数）：glob `docs/flow/*`；唯一未完成（stage ≠ done）则续跑，多个用 `question` 让用户选。
- 同一阶段重试 ≤3 轮、总轮次 ≤6；超限即停，汇报卡点与已尝试动作。
- 阶段间可依状态文件续跑：长会话在闸门后优先 compact，或新开会话只读状态文件接管。

## 失败处置

- 派发被拒只认 `Unknown agent` / `cannot run as a subagent` 两种返回；hidden 档（build / planner / product）不出现在 Available subagents 清单不构成拒绝，不得据此中止或改写阶段。
- 子代理无产出（既无结论也无可核销条目）：按**同一任务**重派 1 次，不自行读取或改写目标内容；仍无产出 ⇒ 中止上报。
- 构建 / 静态检查失败：交 build 按自身闭环处理（其失败处置段优先），flow 只记录与转述。
- commit 失败：原样上报，不重试、不换参数（多仓库 / 子模块的机械操作交 build 一次完成）。
