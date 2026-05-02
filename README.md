# He Kaiming Style Research Skill

An unofficial Cursor Skill that distills a Kaiming He-style research perspective from public materials: simple mechanisms, strong baselines, bottleneck-first analysis, careful ablations, and scalable visual representations.

> Disclaimer: This project is based on public materials and independent synthesis. It is not affiliated with, endorsed by, or representative of Kaiming He, MIT, Meta, Microsoft, Google DeepMind, or any related organization.

## What It Helps With

- Reviewing AI / computer vision research ideas
- Designing simple, reproducible, strong baselines
- Analyzing model architecture choices and system bottlenecks
- Turning technique stacks into clearer problem definitions and experimental loops
- Discussing representation learning, self-supervised learning, generative modeling, and scalable vision methods

## What It Does Not Do

- It does not speak for Kaiming He or claim to represent his private views.
- It should not be used for personal, commercial, organizational, or investment advice.
- It does not cover facts after the research cutoff unless the agent first checks current sources.

## Installation

Clone this repository and copy it into your Cursor skills directory:

```bash
git clone https://github.com/<your-username>/he-kaiming-style-research-skill.git
mkdir -p ~/.cursor/skills
cp -R he-kaiming-style-research-skill ~/.cursor/skills/
```

Then ask Cursor with prompts like:

```text
用何凯明式研究视角，帮我评审这个 ViT 改造 idea。
```

```text
从强基线和 ablation 的角度，看这个模型方案哪里不够干净？
```

## Repository Structure

```text
.
├── SKILL.md
├── examples.md
├── references/
│   └── research/
├── LICENSE
└── README.md
```

`SKILL.md` contains the main instructions. `references/research/` keeps supporting notes and source synthesis.

## Sources

The skill is based on public papers, talks, institutional pages, and public profiles. See `SKILL.md` and `references/research/` for details.

## License

MIT License. See `LICENSE`.
