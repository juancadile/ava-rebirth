# AVA: Artificial Virtue Architecture

**A developmental framework for cultivating virtue-like moral dispositions in artificial agents through ontology shaping and practical reasoning.**

---

## Overview

AVA (Artificial Virtue Architecture) is a research project that reframes AI alignment not as post-hoc ethical correction, but as **ethical formation** — a developmental process inspired by naturalized Aristotelian virtue ethics.

### Core Thesis

**Moral competence in artificial agents requires cultivating stable, virtue-like dispositions through controlled development of an agent's perceptual, conceptual, and evaluative ontology.**

Rather than treating ethics as a constraint layer applied after training, AVA proposes that moral competence emerges from:

1. **Salience learning** — training agents to perceive morally relevant features
2. **Dispositional stability** — cultivating consistent value-sensitive responses across contexts
3. **Practical reasoning** — developing meta-cognitive capacity for context-sensitive judgment

---

## Why This Matters

Current AI safety approaches focus on:
- Post-hoc filtering and guardrails
- Rule-based constraint systems
- Alignment as optimization problem

AVA argues these are insufficient because:
- **Ontology shapes ethics**: If an agent's perceptual world is mis-shaped, no downstream moral framework can fix it
- **Virtue requires development**: Stable moral competence cannot be patched in; it must be cultivated through structured learning
- **Context matters**: Practical wisdom (phronesis) requires interpretable, flexible reasoning, not rigid rules

---

## The Three-Module Architecture

### 1. Salience Encoder
Trains the model to notice morally relevant features:
- Harm cues, power asymmetries, consent boundaries
- Long-term consequences and vulnerability markers
- Technical implementation via curated datasets, attention mechanisms, contrastive learning

### 2. Dispositional Formation Layer
Equivalent to Aristotelian virtue — stable patterns of response:
- Learned across varied contexts and generalized to new environments
- Technical implementation via curriculum RL, consistency training, virtue probes

### 3. Practical Wisdom Controller (Phronesis)
Meta-cognitive layer for context-sensitive moral judgment:
- Interprets contextual features, resolves value conflicts
- Simulates long-term outcomes, manages uncertainty
- Technical implementation via meta-RL, chain-of-thought alignment, counterfactual reasoning

---

## Philosophical Foundation

AVA synthesizes:
- **Aristotelian virtue ethics**: Moral character as stable disposition formed through habituation
- **Naturalized epistemology**: Empirically-grounded account of moral development
- **Cognitive science**: Attention, salience, and categorization as basis for ethical judgment
- **Developmental psychology**: Structured learning environments shape competence
- **Modern ML techniques**: Persona vectors, mechanistic interpretability, representation engineering

See [PHILOSOPHY.md](./PHILOSOPHY.md) for detailed philosophical grounding and [RELATED_WORK.md](./RELATED_WORK.md) for connections to contemporary ML research.

---

## Research Program

AVA defines three interconnected research pillars:

### Pillar 1: Ontology Engineering for Moral Agents
How can we shape latent representations so models learn values implicitly?

### Pillar 2: Virtue Probes and Interpretability
How do we measure stability of moral dispositions across distributional shifts?

### Pillar 3: Developmental AI Ethics
How should agents be educated rather than just constrained?

---

## Project Status

**Phase**: Initial setup and architectural design

This project is currently in early research and design phase. No code implementation yet — focus is on establishing rigorous philosophical foundations and technical architecture.

See [ROADMAP.md](./ROADMAP.md) for development phases.

---

## Structure

```
ava-rebirth/
├── README.md              # This file
├── ARCHITECTURE.md        # Technical architecture details
├── PHILOSOPHY.md          # Philosophical foundations
├── RELATED_WORK.md        # Connections to contemporary ML research
├── ROADMAP.md            # Research and development roadmap
├── docs/                 # Extended documentation
├── research/             # Papers, notes, literature review
├── experiments/          # Prototype experiments
└── src/                  # Source code (future)
    ├── salience/         # Salience encoder module
    ├── disposition/      # Dispositional formation layer
    └── phronesis/        # Practical wisdom controller
```

---

## Distinction from Existing Approaches

| Approach | Focus | Limitation |
|----------|-------|------------|
| RLHF | Preference alignment | No stable dispositions |
| Constitutional AI | Rule-following | Brittle, context-insensitive |
| Value Learning | Reward inference | Doesn't address perception |
| **AVA** | **Developmental formation** | **Cultivates virtue-like stability** |

---

## Academic Context

This work sits at the intersection of:
- AI Safety and Alignment
- Machine Ethics
- Mechanistic Interpretability
- Fairness in ML
- Philosophy of Technology

Relevant for researchers in:
- Responsible AI development
- Cognitive architectures for agents
- Value-sensitive design
- Developmental approaches to AI

---

## Future Directions

1. **Theoretical**: Formalize virtue-theoretic learning objectives
2. **Empirical**: Design virtue probe benchmarks
3. **Technical**: Prototype salience encoder with moral attention mechanisms
4. **Applied**: Test on real-world ethical dilemmas in controlled environments

---

## Contact

Juan Cadile
Cornell Tech (prospective)

---

## License

TBD — Research project in development

---

*"Excellence is an art won by training and habituation. We do not act rightly because we have virtue or excellence, but we rather have those because we have acted rightly. We are what we repeatedly do. Excellence, then, is not an act but a habit."*
— Aristotle, Nicomachean Ethics
