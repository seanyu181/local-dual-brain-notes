# local-dual-brain-notes

个人工作笔记，记录 2026-12-21 关于“本地双模型主副脑”和“感受、信号与语言”的讨论。

**状态：未验证的假设和草案，不是首创声明，也不是采购或实施定案。** 如果这里的内容已经被更好的工作覆盖，欢迎指出；之后会删改或归档。

## 这个仓库想保留什么

1. **双模型主副脑的自适应模式切换 RFC 草案**：两个同级别本地模型，在“单主脑 / 串行主副 / 并行左右脑”之间按任务切换；主脑负责最终验收，不另设第三模型当裁判；模型槽位可替换。
2. **本地 96GB 显存双模型服务器的硬件假设**：2× Intel Arc Pro B60 Dual 48G、EPYC 7313、H12SSL-i、PA602、128GB DDR4 的待验证配置和约束。
3. **一篇关于“感受不是语言”的哲学笔记**：疼和痒先于语言；为什么信号会伴随主观体验，是困难问题，不是新理论。

## 已有工作（prior art）

这些方向已经有人做过，不能声称空白：

- [Hiak-Harsha/dynamic-dual-model](https://github.com/Hiak-Harsha/dynamic-dual-model)：Muscle/Full Brain 双路径、路由器、HandoffState、验证和 token 节省。
- [kocort/kocort](https://github.com/kocort/kocort)：云端 Brain + 本地小模型 Cerebellum 的“双脑”安全复核。
- [JavierFrancoLeal/dual-brain-guard](https://github.com/JavierFrancoLeal/dual-brain-guard)：Proposer ≠ Verifier 的跨模型审计，偏 coding agent。
- [nshkrdotcom/trinity_coordinator](https://github.com/nshkrdotcom/trinity_coordinator)：小模型 hidden-state router + Thinker/Worker/Verifier 编排。
- 多智能体辩论、LLM-as-a-judge、agentic workflow orchestrator 也有大量工作。

## 文件

- [`01-dual-brain-orchestration-rfc.md`](./01-dual-brain-orchestration-rfc.md)：主副脑 + 串行/并行模式切换的 RFC 草案。
- [`02-hardware-assumptions.md`](./02-hardware-assumptions.md)：96GB 双模型服务器的硬件假设和验证清单。
- [`03-feeling-signal-language.md`](./03-feeling-signal-language.md)：关于疼、痒、信号和感受的哲学笔记。

## 边界

- 不声称发明了“双模型”“双脑”“路由 + 复核”。
- 不声称这两台机器上的性能、兼容性或 AI 漫剧能力已经验证。
- 不声称“感受”笔记提出了新的意识理论。

## License

文字内容建议按 CC BY 4.0 使用；如后续加入代码，代码部分按 MIT。
