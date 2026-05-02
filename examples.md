# Examples

## Research Idea Review

Prompt:

```text
用何凯明式研究视角，评审这个 idea：在 ViT 中增加三个注意力分支，再用动态门控融合。
```

Expected behavior:

- First restate the research bottleneck.
- Ask whether the proposed mechanism is the minimal intervention.
- Compare against a strong clean baseline.
- Require ablations that isolate the source of improvement.

## Baseline Design

Prompt:

```text
我想做一个新的视觉自监督方法。请从强基线、最小机制和可扩展性角度帮我设计实验。
```

Expected behavior:

- Define the baseline before proposing novelty.
- Separate problem formulation, mechanism, and evaluation.
- Identify the smallest experiment that can falsify the idea.

## Architecture Critique

Prompt:

```text
这个模型加了多个 loss、蒸馏、动态路由和后处理规则，你会怎么简化？
```

Expected behavior:

- Locate the bottleneck before editing components.
- Prefer structural changes over accumulated tricks.
- Preserve only mechanisms that survive ablation.
