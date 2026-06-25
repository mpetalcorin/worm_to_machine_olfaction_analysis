# Worm-to-Machine Olfaction Atlas

This repository contains a simulated CDISC/ADaM-style artificial olfaction analysis framework inspired by *Caenorhabditis elegans* olfaction and Cornelia Bargmann's classic studies on odorant-guided behaviour.

## Project concept

The central idea is that the biggest challenge in artificial olfaction is not only detecting volatile molecules, but understanding what those chemical signals mean in a living biological context.

This project simulates a worm-to-machine olfaction atlas that combines:

- volatile chemical exposure records
- cross-reactive sensor-array outputs
- *C. elegans* behavioural readouts
- stress and metabolic marker-like variables
- CDISC/SDTM-style domains
- ADaM-style analysis datasets
- machine-learning models for biological odour meaning

## Contents

- `worm_to_machine_olfaction_atlas_adam_cdisc_analysis.ipynb`, full Jupyter notebook
- `worm_olfaction_outputs/`, generated SDTM-style datasets, ADaM-style datasets, tables, listings, graphs, and figures

## Scientific rationale

Cornelia Bargmann and colleagues showed that the simple nervous system of *C. elegans* can detect volatile odorants through defined sensory neurons and convert chemical signals into behavioural decisions such as attraction, avoidance, adaptation, and learned pathogen avoidance.

This project uses that principle to frame artificial olfaction as chemical decision-making, not just chemical detection.

## Note

All datasets are simulated for demonstration and technical discussion. They are benchmarked conceptually against journal-indexed *C. elegans* olfaction studies but are not experimental data.
