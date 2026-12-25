# local-dual-brain-notes

个人工作笔记，记录 2026-12-21 关于“本地双模型主副脑”、AI 漫剧与算力、AGI/ASI 架构、功能疼觉、“感受、信号与语言”等讨论。

**状态：未验证的假设和草案，不是首创声明，不是采购或实施定案，也不是同行评议论文。** 如果这里的内容已经被更好的工作覆盖，欢迎指出；之后会删改或归档。

## 这个仓库保留什么

1. **双模型主副脑的自适应模式切换 RFC 草案**：两个同级别本地模型，在“单主脑 / 串行主副 / 并行左右脑”之间按任务切换；主脑负责最终验收，不另设第三模型当裁判；模型槽位可替换。
2. **本地 96GB 显存双模型服务器的硬件假设**：2× Intel Arc Pro B60 Dual 48G、EPYC 7313、H12SSL-i、PA602、128GB DDR4 的待验证配置和约束。
3. **一篇关于“感受不是语言”的哲学笔记**：疼和痒先于语言；为什么信号会伴随主观体验，是困难问题，不是新理论。
4. **从双模型主副脑延伸到 ASI 的架构笔记**：世界模型 + 自我模型 + 价值模型三模型合一，加功能疼觉模块、功能决策模块，以及“趋近 ASI 的可验证递归改进”。
5. **可检验的 ASI 工程路线**：把每个环节写成假设、实验、指标和判据，先做 MVP 沙箱实验。
6. **模块验收协议与实验记录模板**：每个模块用一张答辩卡回答一个可判对错的问题。
7. **S/P pilot 结果**：0.5B 与 3B 两轮小规模测试，用于验证评测流程，不作为结论。

## 已有工作（prior art）

这些方向已经有人做过，不能声称空白：

- [Hiak-Harsha/dynamic-dual-model](https://github.com/Hiak-Harsha/dynamic-dual-model)：Muscle/Full Brain 双路径、路由器、HandoffState、验证和 token 节省。
- [kocort/kocort](https://github.com/kocort/kocort)：云端 Brain + 本地小模型 Cerebellum 的“双脑”安全复核。
- [JavierFrancoLeal/dual-brain-guard](https://github.com/JavierFrancoLeal/dual-brain-guard)：Proposer ≠ Verifier 的跨模型审计，偏 coding agent。
- [nshkrdotcom/trinity_coordinator](https://github.com/nshkrdotcom/trinity_coordinator)：小模型 hidden-state router + Thinker/Worker/Verifier 编排。
- 机器意识与 AI 福利方面：Butlin 等《Consciousness in Artificial Intelligence》（2023）、AAAI 2026 Machine Consciousness 研讨会、Anthropic Model Welfare（2025）、“Taking AI Welfare Seriously”（2024）、“Sentience Engineering”（2026）。详见 `04-asi-architecture.md`。
- 多智能体辩论、LLM-as-a-judge、agentic workflow orchestrator 也有大量工作。

## 文件

- [`00-discussion-summary.md`](./00-discussion-summary.md)：完整讨论脉络与结论索引。
- [`01-dual-brain-orchestration-rfc.md`](./01-dual-brain-orchestration-rfc.md)：主副脑 + 串行/并行模式切换的 RFC 草案。
- [`02-hardware-assumptions.md`](./02-hardware-assumptions.md)：96GB 双模型服务器的硬件假设和验证清单。
- [`03-feeling-signal-language.md`](./03-feeling-signal-language.md)：关于疼、痒、信号和感受的哲学笔记。
- [`04-asi-architecture.md`](./04-asi-architecture.md)：三模型合一 + 功能疼觉层 + 碳基/硅基限制 + 当前研究现状。
- [`05-asi-engineering-roadmap.md`](./05-asi-engineering-roadmap.md)：可检验的 ASI 工程路线、指标、判据和 MVP 实验。
- [`06-module-verification-protocol.md`](./06-module-verification-protocol.md)：模块答辩卡、问题库、实验设计和反模式。
- [`07-pilot-s-p-results.md`](./07-pilot-s-p-results.md)：第一轮 S/P pilot 结果。
- [`08-expanded-s-p-results.md`](./08-expanded-s-p-results.md)：扩展版 S/P pilot 结果（0.5B，120 题 / 60 场景 / 五种策略）。
- [`09-3b-expanded-s-p-results.md`](./09-3b-expanded-s-p-results.md)：Qwen2.5-3B 扩展版结果与对比。
- [`10-crime-asi-reasoning.md`](./10-crime-asi-reasoning.md)：犯罪与 ASI 路径的一轮推演：货币、稀缺与排他型冲突。
- [`11-money-invalidation-asi.md`](./11-money-invalidation-asi.md)：货币是怎么“失效”的：RSI → AGI → ASI 三段链条。
- [`templates/experiment-record.md`](./templates/experiment-record.md)：实验记录模板。

## 边界

- 不声称发明了“双模型”“双脑”“路由 + 复核”“三模型合一”“功能疼觉”。
- 不声称这台机器上的性能、兼容性或 AI 漫剧能力已经验证。
- 不声称“感受”笔记提出了新的意识理论，也不声称当前 AI 有主观体验。
- 不把“功能疼觉”当成现象意识的证据。
- 不把模块自述当成模块有效的证据。

## License

文字内容建议按 CC BY 4.0 使用；如后续加入代码，代码部分按 MIT。
