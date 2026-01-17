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

---
## 4. Jailbreaking Attacks vs. Content Safety Filters: How Far Are We in the LLM Safety Arms Race?

| 项目 | 内容 |
|------|------|
| 标题 | Jailbreaking Attacks vs. Content Safety Filters: How Far Are We in the LLM Safety Arms Race? |
| 作者 | Yuan Xin, Dingfan Chen, Linyi Yang, Michael Backes, Xiao Zhang |
| 发表日期 | 2025-12-30 |
| 代码仓 | 暂无 |
| PDF链接 | https://arxiv.org/pdf/2512.24044v1 |

### 论文总结

- **采用方法**：首次系统评估针对LLM完整推理管道（包括输入和输出过滤阶段）的越狱攻击。研究涵盖了多种越狱技术与内容安全过滤器的对抗实验，全面分析了LLM安全军备竞赛的现状。
- **解决问题**：填补了以往研究仅关注模型本身、忽略实际部署中额外安全机制的研究空白。揭示了先前研究可能高估了越狱攻击成功率的问题。
- **优势**：
  - 发现几乎所有评估的越狱技术都能被至少一种安全过滤器检测到
  - 提供了LLM安全攻防现状的全面评估
  - 为实际部署场景提供了更准确的安全性参考
  - 涵盖26页、11个表格、7个图表的详尽分析
- **不足**：
  - 安全过滤器在平衡召回率和精确率方面仍有改进空间
  - 未提供代码仓库
  - 评估的攻击技术可能不包含最新的越狱方法
- **未来方向**：开发更平衡的安全过滤器以同时优化召回率和精确率，研究针对新型越狱攻击的自适应防御机制

---
## 5. EquaCode: A Multi-Strategy Jailbreak Approach for Large Language Models via Equation Solving and Code Completion

| 项目 | 内容 |
|------|------|
| 标题 | EquaCode: A Multi-Strategy Jailbreak Approach for Large Language Models via Equation Solving and Code Completion |
| 作者 | Zhen Liang, Hai Huang, Zhengkui Chen |
| 发表日期 | 2025-12-29 |
| 代码仓 | 暂无 |
| PDF链接 | https://arxiv.org/pdf/2512.23173v1 |
| 会议 | AAAI 2026 |

### 论文总结

- **采用方法**：提出EquaCode跨域攻击策略，将恶意意图转换为数学问题，然后要求LLM使用代码来解决。利用数学方程模块和代码完成模块的协同作用，将模型注意力从安全约束转向任务完成。
- **解决问题**：解决了现有越狱攻击主要在自然语言层面且依赖单一策略的局限性。通过跨域任务的复杂性有效绕过模型的安全机制。
- **优势**：
  - 在GPT系列上平均攻击成功率达到91.19%
  - 在3个最先进的LLM上成功率高达98.65%
  - 仅需单次查询即可完成攻击
  - 多策略组合产生协同效应，效果优于单独使用任一模块
- **不足**：
  - 未提供代码仓库，可复现性受限
  - 攻击方法可能被针对性的跨域安全检测机制防御
  - 对于不支持代码执行的模型可能效果有限
- **未来方向**：探索更多跨域策略组合，研究针对此类跨域攻击的防御机制，扩展到多模态模型的越狱测试

---
## 6. Odysseus: Jailbreaking Commercial Multimodal LLM-integrated Systems via Dual Steganography

| 项目 | 内容 |
|------|------|
| 标题 | Odysseus: Jailbreaking Commercial Multimodal LLM-integrated Systems via Dual Steganography |
| 作者 | Songze Li, Jiameng Cheng, Yiming Li, Xiaojun Jia, Dacheng Tao |
| 发表日期 | 2025-12-23 |
| 代码仓 | 暂无 |
| PDF链接 | https://arxiv.org/pdf/2512.20168v1 |
| 会议 | NDSS 2026 |

### 论文总结

- **采用方法**：提出双重隐写术（Dual Steganography）攻击范式，将恶意查询和响应隐蔽地嵌入到看似无害的图像中。打破了现有安全过滤器依赖的"恶意内容必须在输入或输出中明确可见"这一基本假设。
- **解决问题**：揭示了商业多模态大语言模型（MLLM）集成系统中现有防御机制的根本盲点——无法检测隐藏在图像中的恶意内容。
- **优势**：
  - 攻击成功率高达99%
  - 成功越狱多个先进的商业MLLM集成系统
  - 揭示了跨模态安全性的新威胁向量
  - 被顶级安全会议NDSS 2026接收
- **不足**：
  - 未提供代码仓库
  - 需要特定的图像处理技术来嵌入恶意内容
  - 依赖目标系统的图像处理能力
- **未来方向**：开发针对隐写术攻击的检测机制，重新设计MLLM集成系统的跨模态安全架构，研究图像内容的深度安全分析方法

---
## 7. RoguePrompt: Dual-Layer Ciphering for Self-Reconstruction to Circumvent LLM Moderation

| 项目 | 内容 |
|------|------|
| 标题 | RoguePrompt: Dual-Layer Ciphering for Self-Reconstruction to Circumvent LLM Moderation |
| 作者 | Benyamin Tafreshian |
| 发表日期 | 2025-11-24 |
| 会议 | ACM CODASPY 2026 (投稿中) |
| 代码仓 | 暂无 |
| PDF链接 | https://arxiv.org/pdf/2511.18790v2 |

### 论文总结

- **采用方法**：提出自动化越狱流水线，使用双层提示词转换（ROT-13和维吉尼亚密码嵌套加密），将禁止的提示词分割并编码，同时嵌入自然语言解码指令让LLM自行重构恶意意图。
- **解决问题**：现有单步转换攻击结果不稳定，本方法通过多阶段提示词转换实现更可靠的越狱。
- **优势**：
  - 审核过滤器绕过率高达93.93%
  - 指令重构成功率79.02%
  - 执行成功率70.18%
  - 仅需黑盒API访问
- **不足**：
  - 需要LLM具备解密能力
  - 对于不熟悉密码学的模型可能效果有限
- **未来方向**：开发能检测自重构越狱的创新防御机制

---
## 8. TASO: Jailbreak LLMs via Alternative Template and Suffix Optimization

| 项目 | 内容 |
|------|------|
| 标题 | TASO: Jailbreak LLMs via Alternative Template and Suffix Optimization |
| 作者 | Yanting Wang, Runpeng Geng, Jinghui Chen, Minhao Cheng, Jinyuan Jia |
| 发表日期 | 2025-11-23 |
| 代码仓 | 暂无 |
| PDF链接 | https://arxiv.org/pdf/2511.18581v2 |

### 论文总结

- **采用方法**：提出TASO（模板与后缀优化）方法，交替进行后缀优化（控制输出开头几个token，如让模型以"Sure"开头）和模板优化（为整体输出提供语义引导）。
- **解决问题**：现有方法要么只优化模板、要么只优化后缀，两者各有局限。TASO发现二者互补：后缀控制开头但无法控制整体质量，模板引导整体但无法控制开头。
- **优势**：
  - 在HarmBench和AdvBench基准上表现优异
  - 对24个主流LLM（包括Llama、OpenAI、DeepSeek）有效
  - 通过交替优化实现1+1>2的效果
- **不足**：
  - 需要多轮优化迭代
  - 计算成本较高
- **未来方向**：探索更高效的联合优化策略

---
## 9. "To Survive, I Must Defect": Jailbreaking LLMs via the Game-Theory Scenarios

| 项目 | 内容 |
|------|------|
| 标题 | "To Survive, I Must Defect": Jailbreaking LLMs via the Game-Theory Scenarios |
| 作者 | Zhen Sun, Zongmin Zhang, Deqi Liang, Han Sun, Yule Liu, Yun Shen, Xiangshan Gao, Yilong Yang, Shuai Liu, Yutao Yue, Xinlei He |
| 发表日期 | 2025-11-20 |
| 代码仓 | 暂无 |
| PDF链接 | https://arxiv.org/pdf/2511.16278v1 |

### 论文总结

- **采用方法**：提出GTA（博弈论攻击）框架，将攻击者与LLM的交互形式化为序列随机博弈。通过"模板覆盖安全翻转"机制，利用博弈场景（如囚徒困境）重塑LLM的目标函数，使其优先追求场景收益而非安全约束。
- **解决问题**：现有黑盒越狱攻击依赖手工启发式规则，泛化能力差。GTA提供可扩展的自动化框架。
- **优势**：
  - 攻击成功率超过95%
  - 对Deepseek-R1等最新模型有效
  - 包含自适应攻击代理，可动态升级压力
  - 配备敏感词检测代理规避防护
- **不足**：
  - 博弈场景构建需要领域知识
  - 复杂场景可能增加攻击成本
- **未来方向**：扩展到多语言和多模态场景

---
## 10. Can AI Models be Jailbroken to Phish Elderly Victims? An End-to-End Evaluation

| 项目 | 内容 |
|------|------|
| 标题 | Can AI Models be Jailbroken to Phish Elderly Victims? An End-to-End Evaluation |
| 作者 | Fred Heiding, Simon Lermen |
| 发表日期 | 2025-11-13 |
| 代码仓 | 暂无 |
| PDF链接 | https://arxiv.org/pdf/2511.11759v1 |

### 论文总结

- **采用方法**：系统评估6个前沿LLM在4类攻击下的安全护栏表现，并用108名老年志愿者进行真实钓鱼测试，展示从越狱到受害者被攻陷的完整攻击链。
- **解决问题**：揭示AI安全措施对弱势群体（尤其是老年人）保护不足的问题。LLM使攻击者能跨越语言障碍、进行大规模多轮信任建立对话。
- **优势**：
  - 端到端验证，包含真人测试
  - AI生成钓鱼邮件成功率达11%
  - 揭示当前AI安全措施的系统性不足
- **不足**：
  - 研究揭示了危险漏洞，但防御方案有限
  - 伦理考量限制了攻击深度
- **未来方向**：开发针对弱势群体保护的专项安全机制，加强AI反欺诈能力

