# 04 外部评价与批评：何凯明

## 外部正面评价

- 2023 未来科学大奖授予何凯明、孙剑、任少卿、张祥雨，理由是提出深度残差学习，为人工智能做出基础性贡献。
- ResNet 被视为现代深度学习基础结构之一，skip/residual connection 的影响超出视觉领域，进入 Transformer、AlphaFold、生成模型等架构。
- Mask R-CNN 获 ICCV 2017 Marr Prize，被长期视为实例分割和关键点任务的重要强基线。
- PAMI Young Researcher Award、CVPR Best Paper、ICCV Marr Prize、Everingham Prize、Test of Time 等奖项显示其贡献既有即时影响，也有长期影响。
- 社区常用 `simple`、`baseline`、`scalable`、`general framework`、`without bells and whistles` 描述其研究品味。

## 争议与局限

- ResNet 为什么有效仍有不同解释，例如有研究认为它像许多浅层网络路径的集合，而不只是“所有超深层都被充分利用”。
- Mask R-CNN 是强工程基线，但并非端到端分割的最终范式；后来 DETR、SAM 等路线从不同方向扩展或替代部分假设。
- MoCo 依赖负样本、增强策略和队列设计，后续 BYOL、SimSiam、DINO 等方法说明负样本不是唯一道路。
- MAE 的 fine-tuning 表现很强，但 frozen encoder 的 linear probing 有时弱于对比学习路线；像素重建是否学到最优语义目标仍是开放问题。

## 与同行的区别

- 相比 VGG/Inception 路线，ResNet 更像一个极小结构原则，而不是复杂模块堆叠。
- 相比纯 benchmark 型研究者，何凯明的贡献常常变成社区基础设施：ResNet backbone、Faster/Mask R-CNN、Detectron、MoCo、MAE。
- 相比只追求单点指标，他更强调强基线和可迁移机制。

## 来源

- https://www.futureprize.org/en/nav/detail/1434.html
- https://www.eecs.mit.edu/department-of-eecs-announces-2024-promotions/
- https://tc.computer.org/tcpami/awards/pami-young-researcher-award/
- https://tc.computer.org/tcpami/awards/iccv-paper-awards/
- https://www.nature.com/nature-index/news-blog/google-scholar-reveals-most-influential-papers-research-citations-twenty-twenty
- https://arxiv.org/abs/1605.06431
- https://arxiv.org/abs/2003.04297
- https://arxiv.org/abs/2210.08344
