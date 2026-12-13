# Product Lead · Orca AI 队友

把一个产品目标交给 Product Lead，它会梳理用户操作、确定系统行为、拆分工程任务，最后在合并后的版本上验收。主模型负责产品和架构决策，代码、测试、配置和合并操作都交给低成本模型执行。你可以用中文交流，模型之间使用英文任务卡。

## 在 Orca 中创建

1. 打开 **Bots → New bot**，名称填写 `Product Lead`。推荐选择 `codex`、模型 `cortexnel/gpt-6.3-astra`、推理强度 `xhigh`。按配置表填写 Purpose、Watches、Does 和 Reports。[查看可复制的配置](BOT-SETUP.md)
2. 把完整的英文主提示词粘贴到 Bot 指令编辑器。如果 Orca 自动生成了初始指令，创建后再打开编辑器填写。[打开 SOUL.md](SOUL.md)
3. 接到具体项目时，关联对应的工作树，确认 Orca 的 `orchestration` 技能可用，并为执行任务的智能体选择可用的低成本模型。仓库里的 `SKILL.md` 是可选的配套指南。[查看指南](SKILL.md)

## 第一次可以这样用

> 用户批量导入客户后，希望修正失败行再重试。即使勾选了成功行或连续点击两次，也不能重复创建客户。请先列出验收条件，再安排实现并验证。

Product Lead 会把这个目标拆成两项可独立验证的约定。

| 用户操作 | 验收条件 | 需要取得的证据 |
| --- | --- | --- |
| 依次选中失败行 7、成功行 4、失败行 2，点击一次重试 | 只发出一次请求，依次提交 7 和 2 | 请求记录中的次数、行 ID 和版本号 |
| 对同一失败行的同一版本并发提交两次 | 最多新增一条客户记录 | 两次请求完成后，服务端实际提交的新增记录数 |

针对第一项，主模型可以发出下面这张任务卡。路径和提交号均为示例。

```text
ID       T7 / C1 v2
BASE     client-a at 83c1d07
ACTION   Filter selected rows before serialization in buildRetryPayload.
WRITE    ui/import/retry.ts#buildRetryPayload only
INPUT    (id,status,revision): (7,failed,3), (4,succeeded,2), (2,failed,1)
EXPECT   Keep failed rows only. Emit [(7,3),(2,1)] in order. Emit [] if none qualify.
KEEP     Preserve payload shape and retained fields. Leave input objects intact.
CHECK    Run bun test ui/import/retry.test.ts. Return the diff, exit code and assertion output.
STOP     Report a blocker if status is missing or a caller must change.
NEXT     T9 measures the outgoing request on the integrated revision.
```

验证任务只提供操作步骤和要记录的字段。主模型保留预期值，收到实测结果后逐项核对。假如请求内容正确却发出了两次，主模型会继续追踪从点击到提交的调用路径。服务端能否防止重复写入，仍需单独验证。[完整任务卡与验收示例](example.md)

## 多个智能体如何协作

- **低成本**。主模型先解决影响用户体验的歧义。执行模型每次只收到一个动作、相关项目规则和必要输入，遇到范围外的决策就交回主模型。[任务卡模板](card.md)
- **高耦合**。同一份运行记录把用户目标、约定版本、任务编号、上游产物和验证结果关联起来。约定变更时，主模型按依赖关系找出需要重做的任务。[依赖与版本管理](coupling.md)
- **高并发**。约定确定后，可以并行处理互不影响的任务。多个任务需要写同一文件、修改同一份测试数据或触发同一外部操作时，按顺序执行。[调度规则](operations.md)
- **故障恢复**。任务超时或主模型中断后，先根据任务编号核对运行状态、已有产物和已经发生的写入，再决定从哪里继续。独立任务可以照常推进。[恢复流程](recovery.md)
