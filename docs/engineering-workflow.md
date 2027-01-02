# engineering-workflow：工程任务中控

[`engineering-workflow`](../home/dot_agents/skills/engineering-workflow/SKILL.md)
适合一项工作涉及多个目标、多个仓库、分阶段授权，或经历过纠偏和交接的场景。
[全局入口](../home/dot_codex/AGENTS.md)负责提醒读取；也可以显式使用 `$engineering-workflow`。

## 怎么用

无需先整理任务表。给出目标和本轮范围即可。下面三种提法对应同一项工作的不同阶段：

- **看全局**：「把两端回归按工程意图拆开，标清谁等谁的什么结果。本轮只设计。」
  先看父目标还有哪些要求无人负责，再看跨分支依赖。清单能说明时就不必画图。
- **交一项**：「只把 Android 回归交给下一个人，让他不读前面的讨论也能接手。」
  交接要能直接判断输入、操作边界、验收和缺设备时的处理。
  参见[从总览取出一个任务](../home/dot_agents/skills/engineering-workflow/references/guide-intention-groups.md)。
- **改方向**：「这次只调整 Android 的返回行为，检查原有结论哪些还能用。」
  核对受影响的上下游和整体验收。参见[纠偏与跨仓恢复](../home/dot_agents/skills/engineering-workflow/references/guide-continuity.md)。

同一个人或 Agent 也能完成整个过程。拆分工作不要求启动其他 Agent，不创建全局任务库。

## 规则和进度放在哪里

| 需要维护的内容                         | 维护位置                                                                              |
| -------------------------------------- | ------------------------------------------------------------------------------------- |
| 所有任务都要保留的约束、何时读取中控   | [全局 AGENTS.md](../home/dot_codex/AGENTS.md)                                         |
| 怎样划分意图、聚焦、恢复和汇合         | [中控入口](../home/dot_agents/skills/engineering-workflow/SKILL.md)与按需参考         |
| 行为归属、执行命令、目标环境、验收标准 | 项目 `AGENTS.md` 指向的规格与规范                                                     |
| 这次工作的决定、依赖、剩余事项和证据   | 项目已有的 change 或 issue。采用 [OpenSpec](openspec.md) 时沿用其规划；短任务留在对话 |
| UI、测试、Rust 等领域的具体判断        | [相应专项 skill](codex-skills.md#已启用-skill) 与项目规范                             |

维护时从实际失败回查对应位置。误触发先看全局入口和描述，任务交接漏掉约束再看中控，
项目事实过期则回到项目的记录。部署和校验见 [Codex Skill 管理](codex-skills.md#质量约束的使用与维护)。
