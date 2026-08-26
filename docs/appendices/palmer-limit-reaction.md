# Community Reaction to Palmer's Rational Quantum Mechanics

**Paper:** "Rational Quantum Mechanics: Testing Quantum Theory with Quantum Computers"
**Author:** Tim Palmer, University of Oxford, Department of Physics
**Journal:** *Proceedings of the National Academy of Sciences (PNAS)*, March 2026
**arXiv:** [2510.02877v3](https://arxiv.org/abs/2510.02877v3)
**PNAS DOI:** [10.1073/pnas.2523350123](https://www.pnas.org/doi/10.1073/pnas.2523350123)

*See also: [Palmer's Rational Quantum Mechanics — Theory Analysis](./palmer-limit.md)*

---

## Overall Reception: Respectful Skepticism

The dominant reaction from the quantum computing community has been **cautious skepticism**, with more openness from quantum foundations researchers and sharp alarm from the cryptography community — not about the physics, but about how the paper is being misused. The paper was taken seriously enough to generate significant coverage across scientific and technology media, but few practitioners changed their positions as a result.

The paper was not dismissed as crackpottery. Palmer is an Emeritus Royal Society Research Professor at Oxford with a distinguished record in ensemble weather forecasting. The PNAS reviewers — Ivette Fuentes, Nicolas Gisin, Lucien Hardy, and Stephen Hsu — are prominent quantum foundations researchers, and their willingness to recommend publication signals that the paper received a fair hearing from credentialed peers before appearing in print. That said, peer review establishes that a theory is worth discussing, not that it is correct.

---

## Scott Aaronson (UT Austin)

Aaronson gave the most widely-read public response in his April 1, 2026 blog post, ["Quantum computing bombshells that are not April Fools"](https://scottaaronson.blog/?p=9665). His position was nuanced:

- He **credited Palmer** for making a genuinely concrete, falsifiable prediction — that quantum computers will never break RSA encryption — calling this scientifically more respectable than vague skepticism.
- He **expected the prediction to fail**: he anticipated Palmer's worldview would be "refuted before long" as quantum hardware continued to scale.
- Aaronson juxtaposed the Palmer paper against two other announcements the same week: a Caltech/Preskill result on lower-overhead fault tolerance using high-rate codes, and a Google result giving a lower-overhead implementation of Shor's algorithm sufficient to break 256-bit elliptic curve cryptography. Neither outcome was consistent with Palmer's ceiling being reached.

Aaronson also addressed the broader skeptic-versus-optimist debate in a March 2026 exchange with Gil Kalai, "[Scott Aaronson's View of my View About Quantum Computing](https://gilkalai.wordpress.com/2026/03/10/scott-aaronsons-view-of-my-view-about-quantum-computing/)," which provided context for how mainstream theorists evaluate this family of objections.

---

## The Core Empirical Problem

Critics across multiple venues converged on the same fundamental issue:

> Standard quantum mechanics has passed every experimental test conducted over nearly a century. Rational Quantum Mechanics has been confirmed by zero experiments.

No existing experiment has detected the discretization of Hilbert space that RaQM requires. Until RaQM predicts something that standard quantum mechanics cannot — and that prediction is confirmed experimentally — the theory is scientifically interesting but empirically unsupported. The burden of proof lies with the new theory, not with the century-old one.

---

## Hardware Context: The Timing Problem

The publication timing created a particular awkwardness for Palmer's thesis. By early 2026:

- IBM had deployed 433-qubit physical processors.
- Google's Willow system had reached approximately 1,000 physical qubits.
- Atom Computing had launched a 1,225-qubit neutral-atom machine.

Palmer's ceiling of $N_{\text{max}} \leq 1{,}000$ applies to **perfect logical qubits**, not the noisy physical qubits that current hardware counts. That distinction is critical and often gets lost. A 1,000-physical-qubit machine with error rates around $10^{-3}$ is not remotely close to 1,000 logical qubits — it would require hundreds of physical qubits per logical qubit under current error correction schemes, placing logical qubit counts well below even Palmer's lower bound.

Still, the popular framing — captured by [postquantum.com's headline](https://postquantum.com/quantum-research/the-1000-qubit-ceiling/) "The 1,000-Qubit Ceiling That Probably Isn't" — reflected the mainstream view that hardware will falsify the Palmer limit within a few years, whether or not the physical/logical distinction is being tracked carefully.

---

## The Cryptography Community: Alarm About Misuse

The sharpest reaction came not from quantum physicists but from post-quantum cryptography researchers, and it was not directed at the physics:

> "The most dangerous consequence of Palmer's paper is not the paper itself — it is the way it is being weaponized in boardrooms as an argument against urgency."

Several specific concerns were raised:

1. **ECC is more exposed than RSA.** Cryptographers noted that elliptic curve cryptography (256-bit ECC) requires fewer logical qubits to break than 2,048-bit RSA. Current resource estimates for attacking ECC may already approach Palmer's upper bound, undercutting the claim that RaQM provides a safety margin for near-term cryptography.

2. **Migration timelines cannot wait on new physics.** Post-quantum cryptography standardization (NIST PQC) has already produced approved standards. Delaying enterprise migration because of a speculative and untested physics framework represents an unacceptable risk posture.

3. **The ceiling is being cited selectively.** Executives and investors encountering the Palmer paper in summary form often miss the conditional structure of the argument — that the ceiling only kicks in *if* RaQM is correct and *if* the specific gravitational discretization mechanism operates as Palmer proposes.

[The Quantum Insider](https://thequantuminsider.com/2026/03/19/is-rsa-safe-new-study-argues-quantum-computers-face-a-hard-ceiling/) and [Gizmodo](https://gizmodo.com/quantum-computers-will-tap-out-before-breaking-encryption-theory-claims-2000735809) covered this angle extensively.

---

## Quantum Foundations Community: Cautious Interest

Among researchers already focused on the foundations of quantum mechanics — a community that takes seriously the question of whether the continuum structure of Hilbert space is physical or mathematical convention — the reception was more open.

[Quantum Zeitgeist](https://quantumzeitgeist.com/quantum-mechanics-foundations-oxford-physics/) noted that the paper "reminds us that the foundations of quantum mechanics are not settled," connecting it to "some of the deepest unsolved problems in physics — the unification of quantum mechanics and gravity, the nature of information, the meaning of measurement." Some researchers stated Palmer is "on the right path" even if the specific RaQM framework is not yet the final word.

This reaction is worth distinguishing from endorsement. Quantum foundations researchers frequently find speculative frameworks worth exploring; that is the nature of the field. Interest is not the same as confirmation.

---

## Summary

| Stakeholder Group | Reaction | Key Concern |
|---|---|---|
| Mainstream QC researchers | Skeptical | No experimental evidence for Hilbert space discretization |
| Scott Aaronson | Respectful but doubting | Concrete prediction will be refuted by hardware progress |
| Quantum foundations community | Cautiously interested | Connects to deep, genuinely open problems |
| Cryptography / security community | Alarmed | Paper being weaponized against post-quantum migration urgency |
| Science and technology media | Broadly covered, often imprecise | Physical vs. logical qubit distinction frequently lost |

The paper represents a serious intellectual contribution from a credentialed physicist willing to stake out a falsifiable position. The overwhelming consensus, however, is that RaQM remains speculative, that no evidence supports the discretization it requires, and that the quantum computing field expects hardware progress to falsify the Palmer limit within a few years — at which point the theory will either be decisively refuted or force a genuine rethinking of quantum mechanics.

---

## Sources

- [Rational quantum mechanics: Testing quantum theory with quantum computers — PNAS](https://www.pnas.org/doi/10.1073/pnas.2523350123)
- [Rational quantum mechanics: a new theory of quantum physics — Oxford Physics](https://www.physics.ox.ac.uk/news/rational-quantum-mechanics-new-theory-quantum-physics)
- [Quantum computing bombshells that are not April Fools — Scott Aaronson (Shtetl-Optimized)](https://scottaaronson.blog/?p=9665)
- [Scott Aaronson's View of my View About Quantum Computing — Gil Kalai's blog](https://gilkalai.wordpress.com/2026/03/10/scott-aaronsons-view-of-my-view-about-quantum-computing/)
- [Is RSA Safe? New Study Argues Quantum Computers Face a Hard Ceiling — The Quantum Insider](https://thequantuminsider.com/2026/03/19/is-rsa-safe-new-study-argues-quantum-computers-face-a-hard-ceiling/)
- [The 1,000-Qubit Ceiling That Probably Isn't — postquantum.com](https://postquantum.com/quantum-research/the-1000-qubit-ceiling/)
- [Oxford Physics Publishes Research Questioning Quantum Mechanics Foundations — Quantum Zeitgeist](https://quantumzeitgeist.com/quantum-mechanics-foundations-oxford-physics/)
- [Quantum computers could have a fundamental limit after all — Phys.org](https://phys.org/news/2026-03-quantum-fundamental-limit.html)
- [Quantum Computers Will Tap Out Before Breaking Encryption, Theory Claims — Gizmodo](https://gizmodo.com/quantum-computers-will-tap-out-before-breaking-encryption-theory-claims-2000735809)
- [arXiv:2510.02877v3](https://arxiv.org/abs/2510.02877v3)
