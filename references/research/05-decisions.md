# 05 关键决策与行动：何凯明

## 决策节点

### 2009-2011：从经典视觉先验切入

暗通道先验与引导滤波都体现“简单观察 + 可验证统计规律 + 工程可落地”。这形成了后续一贯风格：先找一个强结构，而不是堆复杂系统。

### 2011-2016：MSRA 阶段转向深度视觉

SPP-net、PReLU/He initialization、Faster R-CNN、ResNet 都围绕深度视觉的训练和系统瓶颈展开。选择逻辑不是“模型更大”，而是先解决固定输入、重复计算、深度退化、初始化等基础障碍。

### 2015-2016：ResNet 把深度问题改写为优化问题

更深网络理论上表达力更强，但训练误差反而上升。ResNet 的关键决策是：不直接学习完整映射 `H(x)`，而学习残差 `F(x)=H(x)-x`，用 shortcut 改变优化路径。

### 2016-2024：FAIR 阶段构建视觉基础设施

Mask R-CNN、FPN、Detectron、MoCo、MAE 体现了从单篇论文到社区基线的转变。FAIR 环境提供大规模实验、开源框架、检测/分割团队协作，使这些工作成为可复用工具链。

### 2019-2022：从监督视觉转向自监督表征学习

MoCo、SimSiam、MAE 回应监督数据和 ImageNet 预训练的瓶颈。转向不是断裂，而是从“任务性能”上移到“通用表征”。

### 2024 以后：MIT 阶段扩展到跨学科 AI 与生成建模

MIT 资料显示，他关注从复杂世界学习表征、发展智能，并把 AI 看作跨学科共同语言。近年公开报告继续追问生成建模能否更端到端。

## 可转化为启发式

1. 优先找结构性瓶颈，不追热点名词。
2. 偏好简单但能放大的机制。
3. 先解决训练/工程可行性，再追求规模。
4. 沿着“基础模块 -> 通用框架 -> 生态基线”推进。
5. 在范式切换早期进入，但用扎实实验站稳。
6. 选择环境时匹配问题规模：MSRA 适合深度视觉突破，FAIR 适合大规模开放研究，MIT 适合长期研究和跨学科连接。

## 来源

- https://people.csail.mit.edu/kaiming/
- https://engineering.mit.edu/people/kaiming-he
- https://news.mit.edu/2025/creating-common-language-kaiming-he-0207
- https://openaccess.thecvf.com/content_cvpr_2016/html/He_Deep_Residual_Learning_CVPR_2016_paper.html
- https://research.facebook.com/publications/mask-r-cnn/
- https://arxiv.org/abs/1911.05722
- https://openaccess.thecvf.com/content/CVPR2022/html/He_Masked_Autoencoders_Are_Scalable_Vision_Learners_CVPR_2022_paper.html
