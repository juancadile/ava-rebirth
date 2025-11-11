# Related Work and Technical Connections

This document connects AVA to recent advances in ML research, particularly mechanistic interpretability, representation engineering, and alignment techniques from leading AI labs.

---

## Core Insight: AVA as Integration Framework

AVA doesn't start from scratch — it **integrates and reframes** cutting-edge ML techniques within a unified virtue-theoretic framework.

Key synthesis:
- **Mechanistic interpretability** → Tools for measuring moral dispositions
- **Representation engineering** → Ontology shaping for moral salience
- **Constitutional AI** → Base layer for value learning
- **RLHF** → Extended with virtue-specific objectives

---

## 1. Anthropic's Research

### 1.1 Persona Vectors (Anthropic, 2024)

**Paper**: "Persona Vectors: Monitoring and Controlling Character Traits in Language Models"

**Key Contributions**:
- Character traits can be represented as directions in latent space
- Persona vectors enable controllable trait expression
- Traits are measurable and steerable across contexts

**Connection to AVA**:

This is **directly applicable to the Dispositional Formation Layer**:

- **Virtue as vector**: Each virtue (honesty, fairness, care) can be operationalized as a persona vector
- **Stability measurement**: Virtue probes measure consistency of virtue vectors across contexts
- **Intervention**: Use steering vectors to reinforce virtuous dispositions during training

**Technical Integration**:
```
Dispositional Formation Layer:
├── Learn virtue vectors (honesty, fairness, courage)
├── Measure vector stability across distributional shifts
├── Apply steering during curriculum RL
└── Probe for dispositional drift
```

**Open Questions for AVA**:
- Can we compose multiple virtue vectors coherently?
- How do virtue vectors interact with the Phronesis module?
- What is the relationship between virtue vectors and moral salience attention?

---

### 1.2 Constitutional AI (Anthropic, 2022-2024)

**Key Contributions**:
- Self-critique and revision based on constitutional principles
- Reduces need for human feedback through principle-based learning
- Scales to complex value alignment

**Connection to AVA**:

Constitutional AI provides a **complementary base layer**:

- AVA's Salience Encoder can identify where constitutional principles apply
- Phronesis module can incorporate constitutional reasoning as one deliberative strategy
- Constitutional AI trains *what* values to follow; AVA trains *how* to perceive and apply them

**Technical Integration**:
- Use Constitutional AI for initial value alignment
- Add AVA layers on top for dispositional stability and practical reasoning
- Constitutional principles become inputs to the Phronesis controller

---

### 1.3 Mechanistic Interpretability (Anthropic, ongoing)

**Key Contributions**:
- Circuit discovery in transformers
- Causal intervention on attention heads and neurons
- Understanding model representations at a mechanistic level

**Connection to AVA**:

This is **essential for the Salience Encoder**:

- **Moral attention heads**: Identify and train specific attention heads for moral features
- **Causal probes**: Intervene on circuits to test salience detection
- **Interpretability audits**: Ensure moral reasoning is happening in expected ways

**Technical Integration**:
```
Salience Encoder + Mechanistic Interpretability:
├── Identify attention heads specialized for moral features
├── Use causal scrubbing to verify moral circuits
├── Activation patching to test counterfactuals
└── Circuit analysis for debugging moral blindness
```

---

## 2. Representation Engineering

### 2.1 Representation Engineering (Zou et al., 2023)

**Key Contributions**:
- Control LLM behavior by reading and modifying representations
- Activation steering for truthfulness, bias reduction, emotion
- Linear probing for concept detection

**Connection to AVA**:

This is the **technical backbone of ontology shaping**:

- **Moral concept probes**: Train linear classifiers on moral feature representations
- **Activation steering**: Guide model toward virtue-aligned representations
- **Contrastive learning**: Learn moral vs non-moral representation clusters

**Technical Integration**:
- Salience Encoder uses representation engineering for moral feature detection
- Dispositional layer uses activation steering to reinforce stable virtue patterns
- Phronesis module reads representations to inform meta-reasoning

---

## 3. Value Learning and Alignment

### 3.1 RLHF (Reinforcement Learning from Human Feedback)

**Key Contributions**:
- Learn reward models from human preferences
- Widely used for LLM alignment (GPT-4, Claude, etc.)

**Limitations for AVA**:
- Captures preferences, not stable dispositions
- No guarantee of cross-context consistency
- Doesn't address perceptual ontology

**AVA Extension**:
- Use RLHF as base layer for preference learning
- Add virtue-specific reward shaping (consistency, stability, generalization)
- Integrate with curriculum RL for dispositional formation

---

### 3.2 Cooperative Inverse Reinforcement Learning (Hadfield-Menell et al., 2016)

**Key Contributions**:
- Model uncertainty over human values
- Active learning to resolve value ambiguity

**Connection to AVA**:

This informs the **Phronesis module's uncertainty handling**:

- When uncertain about values, query for more information
- Recognize limits of moral knowledge (epistemic humility)
- Defer to human judgment when appropriate

---

### 3.3 Debate and Amplification (Irving et al., OpenAI)

**Key Contributions**:
- Use debate between models to surface truth
- Amplify human judgment through AI assistance

**Connection to AVA**:

This can enhance **Phronesis reasoning**:

- Internal debate between competing moral considerations
- Chain-of-thought with adversarial self-critique
- Amplify practical wisdom through multi-perspective reasoning

---

## 4. Cognitive Architectures

### 4.1 System 1 vs System 2 (Dual-Process Theory)

**From cognitive science** (Kahneman, Stanovich):

- System 1: Fast, intuitive, automatic
- System 2: Slow, deliberative, effortful

**Connection to AVA**:

This maps cleanly to AVA's architecture:

| Cognitive System | AVA Module | Function |
|-----------------|------------|----------|
| System 1 | Salience Encoder + Disposition Layer | Fast moral intuitions and habits |
| System 2 | Phronesis Module | Slow deliberative moral reasoning |

**Technical Integration**:
- Train fast dispositional responses through repeated practice
- Use Phronesis for complex, high-stakes, or novel situations
- Meta-controller decides when to engage deliberation vs rely on habits

---

### 4.2 Hierarchical RL (Options Framework)

**Key Contributions**:
- Temporal abstraction in RL
- Learn reusable sub-policies
- Meta-controller selects which policy to execute

**Connection to AVA**:

This is the **architecture for Phronesis**:

- Virtues as **options** (reusable moral policies)
- Phronesis as **meta-controller** (selects which virtue to enact)
- Context interpretation determines option selection

---

## 5. Fairness and Bias Research

### 5.1 Fairness Through Awareness (Dwork et al.)

**Key Contributions**:
- Individual fairness metrics
- Similarity-preserving mappings
- Context-aware fairness definitions

**Connection to AVA**:

Fairness is **one virtue among many**:

- Salience Encoder trained to detect fairness-relevant features
- Fairness as a disposition in the Dispositional Layer
- Phronesis resolves conflicts between fairness and other values

---

### 5.2 Causal Fairness

**Key Contributions**:
- Use causal models to define fair treatment
- Distinguish direct vs indirect discrimination
- Path-specific fairness metrics

**Connection to AVA**:

This informs **Phronesis counterfactual reasoning**:

- Simulate causal effects of decisions on different stakeholders
- Trace downstream consequences through causal graphs
- Adjudicate fairness using causal rather than purely statistical criteria

---

## 6. Cognitive Science and Moral Psychology

### 6.1 Moral Foundations Theory (Haidt)

**Key Contributions**:
- Identify cross-cultural moral foundations (harm, fairness, loyalty, authority, purity)
- Moral intuitions precede moral reasoning
- Culture shapes which foundations are emphasized

**Connection to AVA**:

This informs **dataset design for Salience Encoder**:

- Tag training data with moral foundation categories
- Ensure coverage across all foundations
- Recognize cultural variation in foundation weighting

---

### 6.2 Moral Expertise (Dreyfus & Dreyfus; Annas)

**Key Contributions**:
- Expertise develops through stages: novice → expert
- Experts perceive situations holistically
- Practical wisdom is skill-like, not rule-following

**Connection to AVA**:

This justifies the **developmental training pipeline**:

- Start with explicit rules and demonstrations (novice stage)
- Progress through curriculum of increasing complexity
- End with flexible, context-sensitive judgment (expert stage)

---

## 7. Comparing AVA to Other Approaches

| Approach | Primary Mechanism | Stability | Interpretability | Context-Sensitivity | AVA Integration |
|----------|-------------------|-----------|------------------|---------------------|-----------------|
| **RLHF** | Reward learning | Low | Low | Medium | Base layer |
| **Constitutional AI** | Principle-following | Medium | High | Medium | Complement to Phronesis |
| **Persona Vectors** | Latent steering | Medium | High | Medium | Core tool for Disposition Layer |
| **Mechanistic Interpretability** | Circuit analysis | N/A | Very High | N/A | Essential for Salience debugging |
| **Representation Engineering** | Activation control | Medium | High | Low | Ontology shaping tool |
| **Debate/Amplification** | Multi-agent reasoning | Medium | High | High | Phronesis enhancement |
| **AVA** | Developmental formation | **High** | **High** | **Very High** | **Integrative framework** |

---

## 8. Open Research Questions

### Bridging Questions

1. **Compositionality**: How do persona vectors for different virtues compose? Can we have a model that is simultaneously honest, fair, and kind?

2. **Stability vs Flexibility**: Virtue requires both stability (consistent dispositions) and flexibility (context-sensitivity). How to balance these?

3. **Measurement**: What are rigorous metrics for "dispositional stability"? Can we extend persona vector research to measure cross-context virtue consistency?

4. **Scalability**: Do these techniques scale to frontier models (100B+ parameters)?

5. **Generalization**: Can virtue learned in text-based environments transfer to embodied agents? Multimodal systems?

### Novel Contributions AVA Could Make

1. **Virtue Probe Benchmark**: Standardized tests for measuring dispositional virtues across contexts (extending persona vector work)

2. **Unified Framework**: First integrated architecture combining salience, disposition, and practical reasoning

3. **Developmental Paradigm**: Explicit training curriculum for moral character formation (not just preference alignment)

4. **Philosophical Rigor**: Grounding in virtue ethics provides coherent account of what we're optimizing for

---

## 9. Collaboration Opportunities

### With Anthropic
- Apply persona vector techniques to virtue measurement
- Use Constitutional AI as base layer for AVA experiments
- Leverage mechanistic interpretability tools for salience debugging

### With Representation Engineering Community
- Extend activation steering to moral ontology shaping
- Develop causal probes for moral reasoning
- Create benchmarks for moral concept detection

### With AI Safety Orgs (Redwood, MIRI, ARC)
- Test AVA on realistic deployment scenarios
- Adversarial robustness evaluation
- Long-term safety analysis

---

## 10. Next Steps

1. **Literature Deep-Dive**:
   - Read persona vectors paper in detail
   - Study Anthropic's mechanistic interpretability work
   - Review representation engineering techniques

2. **Technical Design**:
   - Specify how persona vectors integrate with Dispositional Layer
   - Design virtue probe benchmark extending persona vector methodology
   - Plan mechanistic interpretability audits for Salience Encoder

3. **Collaboration**:
   - Reach out to Anthropic researchers
   - Connect with representation engineering community
   - Identify potential research partnerships

---

## Key References

**Anthropic**:
- Persona Vectors paper (2024)
- Constitutional AI papers (2022-2024)
- Mechanistic interpretability series

**Representation Engineering**:
- Zou et al., "Representation Engineering" (2023)
- Activation steering literature

**Alignment**:
- Christiano et al., "Deep RLHF" (2017)
- Irving et al., "AI Safety via Debate" (2018)

**Cognitive Science**:
- Haidt, "The Righteous Mind" (2012)
- Kahneman, "Thinking, Fast and Slow" (2011)

---

*AVA stands on the shoulders of giants. This document ensures we build on the best contemporary research while offering a distinctive, integrative vision.*
