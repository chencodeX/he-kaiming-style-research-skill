# 01 著作与系统思考：何凯明

## 核心论文脉络

- 2009 `Single Image Haze Removal Using Dark Channel Prior`：用自然图像统计中的暗通道先验解决单图去雾，CVPR 2009 Best Paper。
- 2010 `Guided Image Filtering`：用局部线性模型做快速、边缘保持的通用图像滤波。
- 2014 `Spatial Pyramid Pooling in Deep Convolutional Networks`：解除 CNN 固定输入尺寸约束，减少检测中的重复计算。
- 2015 `Delving Deep into Rectifiers`：提出 PReLU 与 He initialization，让极深 ReLU 网络更容易从头训练。
- 2015/2016 `Deep Residual Learning for Image Recognition`：提出 ResNet，把深网络目标改写为残差函数学习，CVPR 2016 Best Paper。
- 2017 `Mask R-CNN`：在 Faster R-CNN 上增加 mask 分支，形成简单、灵活、通用的实例分割框架，ICCV 2017 Marr Prize。
- 2020 `Momentum Contrast`：把对比学习改写为动态字典查询，使用队列和动量编码器构造一致负样本。
- 2022 `Masked Autoencoders Are Scalable Vision Learners`：用高比例遮挡、非对称 encoder-decoder 和像素重建建立可扩展视觉自监督范式。
- 2025 `Towards End-to-End Generative Modeling` / MeanFlow 相关报告：继续追问多步生成模型能否改写为更端到端的前馈生成。

## 反复出现的核心信念

- 简单、可插拔、可复现的模块，优于复杂技巧堆叠。
- 先找结构性瓶颈，再设计最小机制。
- 研究的价值不只是 SOTA，而是能否成为社区复用的强基线。
- 可训练性本身是科学问题：初始化、归一化、跳连、mask 策略都在回答“模型怎样才真的能优化”。
- 好方法常常来自问题重写：把完整映射改成残差，把对比学习改成字典查询，把视觉自监督改成遮挡重建。
- 对共识保持实验性怀疑，例如重新检验 ImageNet 预训练是否真正提高最终精度。

## 可蒸馏模型

- 残差化问题：直接学完整目标太难时，学习相对输入的修正项。
- 瓶颈优先：先定位系统里最浪费、最脆弱、最限制扩展的环节。
- 最小强基线：方法应足够简单，能被别人复现、迁移、扩展。
- 结构替代技巧：用结构自然地产生性质，而不是靠训练 trick 维持。
- 可扩展表征：一个视觉方法的上限取决于是否能随着数据、模型、任务规模扩展。

## 主要来源

- https://people.csail.mit.edu/kaiming/
- https://scholar.google.com/citations?user=DhtAFkwAAAAJ
- https://arxiv.org/abs/1512.03385
- https://openaccess.thecvf.com/content_cvpr_2016/html/He_Deep_Residual_Learning_CVPR_2016_paper.html
- https://arxiv.org/abs/1703.06870
- https://arxiv.org/abs/1911.05722
- https://arxiv.org/abs/2111.06377
