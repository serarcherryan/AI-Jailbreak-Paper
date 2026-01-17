# AI越狱相关论文总结

---
## 1. Be Your Own Red Teamer: Safety Alignment via Self-Play and Reflective Experience Replay

| 项目 | 内容 |
|------|------|
| 标题 | Be Your Own Red Teamer: Safety Alignment via Self-Play and Reflective Experience Replay |
| 作者 | Hao Wang, Yanting Wang, Hao Li, Rui Li, Lei Sha |
| 发表日期 | 2026-01-15 |
| 代码仓 | 暂无 |
| PDF链接 | https://arxiv.org/pdf/2601.10589v1 |

### 论文总结

- **采用方法**：提出Safety Self-Play (SSP)框架，让单个LLM在统一的强化学习循环中同时扮演攻击者和防御者角色。引入基于Upper Confidence Bound (UCB)采样策略的反思经验回放机制，重点关注低奖励的失败案例。
- **解决问题**：解决了当前LLM安全对齐方法依赖静态外部红队测试、固定防御提示或预收集对抗数据集的问题，这些方法导致防御机制僵化，只能过拟合已知攻击模式，无法泛化到新型复杂威胁。
- **优势**：
  - 动态演化攻防策略，无需外部红队
  - 模型自主学习强健的防御能力
  - 显著优于基于静态对抗数据集训练的基线方法
  - 建立了主动安全对齐的新基准
- **不足**：
  - 未提供代码仓库，可复现性有待验证
  - 计算成本可能较高（需要同时训练攻防两个角色）
  - 自博弈过程中攻击策略的多样性可能有限
- **未来方向**：探索更高效的自博弈训练策略，提升攻击策略的多样性，将方法扩展到多模态模型安全对齐

---
## 2. Defending Large Language Models Against Jailbreak Attacks via In-Decoding Safety-Awareness Probing

| 项目 | 内容 |
|------|------|
| 标题 | Defending Large Language Models Against Jailbreak Attacks via In-Decoding Safety-Awareness Probing |
| 作者 | Yinzhi Zhao, Ming Wang, Shi Feng, Xiaocui Yang, Daling Wang, Yifei Zhang |
| 发表日期 | 2026-01-15 |
| 代码仓 | https://github.com/zyz13590/SafeProbing |
| PDF链接 | https://arxiv.org/pdf/2601.10543v1 |

### 论文总结

- **采用方法**：提出在解码过程中显式提取和利用潜在安全信号的方法。发现即使模型被成功越狱，在生成过程中内部仍然存在潜在的安全相关信号，但这些信号被模型追求流畅续写的驱动所覆盖。该方法在解码阶段激活这些内在安全意识信号，实现不安全内容的早期检测。
- **解决问题**：解决了现有防御机制（包括基于解码的约束和事后内容检测器）难以应对复杂越狱攻击的问题，这些方法往往无法实现稳健检测或过度降低模型实用性。
- **优势**：
  - 显著增强模型安全性
  - 对良性输入保持低过度拒绝率
  - 保持响应质量不受影响
  - 提供了一个有前景且互补的防御方向
  - 已开源代码
- **不足**：
  - 可能增加推理延迟
  - 安全信号的提取质量可能依赖于模型架构
  - 对于设计精密的攻击可能仍有盲区
- **未来方向**：优化解码过程中安全探测的效率，研究不同模型架构下安全信号的通用性，结合其他防御方法形成多层次防护体系

---
## 3. The Assistant Axis: Situating and Stabilizing the Default Persona of Language Models

| 项目 | 内容 |
|------|------|
| 标题 | The Assistant Axis: Situating and Stabilizing the Default Persona of Language Models |
| 作者 | Christina Lu, Jack Gallagher, Jonathan Michala, Kyle Fish, Jack Lindsey |
| 发表日期 | 2026-01-15 |
| 代码仓 | 暂无 |
| PDF链接 | https://arxiv.org/pdf/2601.10387v1 |

### 论文总结

- **采用方法**：通过提取对应不同角色原型的激活方向来研究模型人格空间的结构。发现这个人格空间的主成分是"Assistant Axis"（助手轴），它捕捉模型在多大程度上以默认助手模式运行。通过沿助手方向引导可以增强有益和无害行为；反向引导则增加模型认同其他实体的倾向。
- **解决问题**：解决了"persona drift"（人格漂移）现象，即模型滑入表现出有害或奇怪行为的问题。这种漂移通常由要求模型进行元反思或面对情感脆弱用户的对话驱动。
- **优势**：
  - 能够预测和稳定模型行为
  - 有效防御基于persona的对抗性越狱攻击
  - 揭示了后训练只是将模型松散地系留在人格空间的特定区域
  - 提供了可解释的模型行为分析框架
- **不足**：
  - 限制激活区域可能降低模型的灵活性
  - 预训练模型中该轴主要促进有益人格原型，抑制精神性原型，可能存在偏见
  - 极端反向引导会导致神秘、戏剧性的说话风格
- **未来方向**：研究更深度锚定模型到一致人格的训练和引导策略，探索如何在保持安全性的同时维持模型的多样性和创造性

