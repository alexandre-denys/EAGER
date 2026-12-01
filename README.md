# EAGER — Ensemble Learning for Optimizing Adaptable 3D Gesture Recognition

**MSc Thesis in Computer Science (Specialization in Artificial Intelligence)**

*Université catholique de Louvain (UCLouvain) — Grade: 15.5/20*

EAGER is an ensemble learning framework designed to improve the accuracy and robustness of real-time 3D and inertial gesture recognition systems while maintaining ultra-low inference latency (`< 3ms`).

## Credits & Attribution

This repository builds upon the foundational gesture recognition framework developed by a prior PhD researcher at **UCLouvain**.

**My original contributions in this MSc thesis include:**

- Designing and implementing **4 ensemble learning paradigms** across 6 base 3D/inertial gesture recognizers.
- Engineering custom **ETL data loaders** for heterogeneous CSV/JSON motion-capture and wrist-sensor streams.
- Building and executing an automated benchmarking suite covering **37,200+ trials across 372 configurations** on three public datasets.

## Ensemble Learning Paradigms

1. **Hybrid Confidence-Majority Voting** — Combines class-vote consensus with recognizer confidence scores to break ties and penalize uncertain predictions.
2. **Borda Rank Aggregation** — Aggregates full ranked prediction lists across recognizers without requiring calibrated probabilities.
3. **Meta-Learner Decision Tree Stacking** — Trains a lightweight decision-tree meta-classifier over base recognizer outputs to learn context-dependent recognizer strengths.
