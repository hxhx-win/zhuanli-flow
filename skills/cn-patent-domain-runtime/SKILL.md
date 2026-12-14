---
name: cn-patent-domain-runtime
description: 中文发明专利工作流入口。用于从项目扫描专利方向、分析主线、现有技术检索、交底书起草与发明人审核、正式稿、代理师审稿到 DOCX 导出。按请求选择单步技能或完整流程。已有 patent-iteration-state.json 时可恢复进度。
---

# 中文发明专利 Domain Runtime

为宿主 Agent 提供完整专利流程的确定性路由、校验和受控状态迁移。Runtime 不直接运行 LLM、创建子 Agent、调用专业工具或代替宿主执行 `must_load`；具体规则见下方 reference + scripts。

## 先确定范围

- 只做单步时，读取同级目录 `../cn-patent-<名称>/SKILL.md`，按该技能的输入条件执行，交付后结束。缺少输入时指出具体缺项，不自动扩展为完整流程。
- 未选方向先交给 `repo-scout`。已选方向按需使用 `mainline-analysis`、`prior-art-search`、`disclosure-draft`、`disclosure-review`、`formal-drafting`、`attorney-review` 或 `docx-export`。单步导出仍须遵守已有流程的交付授权。
- 完整起草或续跑才进入下列状态机。脚本路径相对本技能目录解析，项目资料、状态和产物路径相对用户项目根目录解析。

## Codex / GPT-6.3 Astra 长任务

1. 标明本轮目标、阶段和验收产物。有任务列表工具时同步进度。新项目按启动顺序初始化，已有状态禁止覆盖。
2. 续跑、上下文压缩或外部交接后，先执行 `python scripts/domain-runtime.py status --include-route --state-path "<状态文件>"`。核对项目、当前阶段、已确认决策和产物。若多个项目无法区分，先确认目标。
3. `ok` 只表示查询是否成功。若 `route.blocking` 为真，列出 `route.missing` 并补齐后重查，禁止执行 `original_route`。若已完成则结束。执行者未知或 `route.skill_available=false` 时报告具体缺项。
4. 根据 `executor_info.type` 分派。将 `route.skill_path` 交给对应执行者读取，并遵守 `must_load`。只传当前阶段所需路径、已确认事实、输出范围和验收条件。恢复时先核验已有产物，避免重复派单或重复写入。
5. 等待用户决策期间暂停依赖该答案的步骤。收到答复后复核当前阶段和问题是否仍匹配，再记录决策。不得将历史摘要、默认选项或超时视为确认。

## 阶段总图

```mermaid
flowchart LR
    s0[step 0 环境/状态] --> s1[step 1 主线] --> s2[step 2 检索]
    s2 --> s3r[step 3 评审] --> s3d[step 3 交底书] --> s3i[step 3 发明人审核] --> s3p[step 3 分流]
    s3i -.rollback.-> s1
    s3i -.rollback.-> s2
    s3p -.handoff.-> hp[专利部接手] --> ga[Gate A 段]
    s3p -.local.-> ga
    ga --> s4[step 4 正式稿] --> s5[step 5 风险] --> s6[step 6 审稿]
    s6 --> gb[Gate B] --> s8[step 8 修订] --> gc[Gate C] --> done[完成]
```

## 阶段执行者

| 阶段 | 执行者 | 派 subagent |
|---|---|---|
| 1/2/3 评审/3 交底/4/6/8 | 对应子 skill | 是 (N0 纪律) |
| 3 发明人审核 | `cn-patent-disclosure-review` | 否（主跑型） |
| 0/Gate A/handoff/分流/5/7/9 | 宿主 Agent | 否 |

详见 [references/agent-tool-mapping.md](references/agent-tool-mapping.md)。

## 必读 reference (3 份)

- [references/orchestration-philosophy.md](references/orchestration-philosophy.md)：协作哲学（为什么）
- [references/state-machine-reference.md](references/state-machine-reference.md)：状态机入口（怎么查）
- [references/agent-tool-mapping.md](references/agent-tool-mapping.md)：N0 派单契约

## 脚本入口

- `scripts/domain-runtime.py status|validate|transition`：统一 Runtime CLI；新调用优先使用此入口
- `scripts/validate-stage.py --state-path X --stage S --mode enter|exit`：断言前置/出口
- `scripts/get-next-step.py --state-path X`：计算下一步
- `scripts/handoff-package.py` / `handoff-pickup.py`：交接

## 脚本调用纪律（硬约束）

- 宿主进入新 stage 前 → 跑 `domain-runtime.py validate --mode enter`；返回 `ok=false` 则必须停下补料或询问用户
- subagent 返回 / stage 完成后 → 跑 `domain-runtime.py validate --mode exit`；返回 `ok=false` 则必须补派或追问
- exit 通过后由宿主调用 `domain-runtime.py transition --from-stage S --to-stage T`；禁止宿主直接改 `state.current_stage`
- Runtime 在锁内复核来源阶段、前置/出口条件和推导目标，并原子写入流程控制字段
- **仅限已授权的完整流程**，遇到用户要求暂停、等待确认或校验阻塞时保留进度。按 Runtime 的 `next_action` 推进，只有 `completed` 才表示流程完成
- **按 Runtime 响应的 `executor_info` 决定下一步动作**：`type=main_run_skill` 必须先 Read `must_load` 列表里的文件再继续；`do_not_merge_user_questions=true` 时禁止合并多档 AskUserQuestion
- **step 0 出口附加**：把 `env-check.json` 的 `warnings` 数组逐条在对话中 echo 给用户（字体缺失、缺工具等），避免下游 docx 阶段才暴露
- Runtime 只返回任务契约；宿主 Agent 负责加载 Skill、创建子 Agent、执行工具、用户交互和专业结果回写

## Gate

- Gate A：起草前决策完成 + 用户确认进起草
- Gate B：审稿意见 + 用户反馈双方就位
- Gate C：质量检查通过 + 用户授权交付

## 状态与脚本

- 状态文件：`patent/<patent-slug>/state/patent-iteration-state.json`
- 模板：[assets/patent-iteration-state.template.json](assets/patent-iteration-state.template.json)
- 历史兼容（旧 state 缺新字段）：`scripts/new-iteration-state.py --migrate-from <old.json>`

## 子 skill 引用

- 前置可选：`cn-patent-repo-scout`
- 必要前置：`cn-patent-mainline-analysis` / `cn-patent-prior-art-search` / `cn-patent-disclosure-draft` / `cn-patent-disclosure-review` / `cn-patent-formal-drafting` / `cn-patent-attorney-review`
- 关联可选：`cn-patent-docx-export`（Gate C 通过后导出）
