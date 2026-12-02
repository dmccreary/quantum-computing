# A Skeptic's Guide to Quantum Computing

[![MkDocs](https://img.shields.io/badge/Made%20with-MkDocs-526CFE?logo=materialformkdocs)](https://www.mkdocs.org/)
[![Material for MkDocs](https://img.shields.io/badge/Material%20for%20MkDocs-526CFE?logo=materialformkdocs)](https://squidfunk.github.io/mkdocs-material/)
[![Zensical](https://img.shields.io/badge/Also%20builds%20with-Zensical-1a1a2e)](https://zensical.org)
[![GitHub Pages](https://img.shields.io/badge/View%20on-GitHub%20Pages-blue?logo=github)](https://dmccreary.github.io/quantum-computing/)
[![Claude Code](https://img.shields.io/badge/Built%20with-Claude%20Code-DA7857?logo=anthropic)](https://claude.ai/code)
[![Claude Skills](https://img.shields.io/badge/Uses-Claude%20Skills-DA7857?logo=anthropic)](https://github.com/dmccreary/ibook-skills)
[![p5.js](https://img.shields.io/badge/p5.js-ED225D?logo=p5.js&logoColor=white)](https://p5js.org/)
[![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)](https://developer.mozilla.org/en-US/docs/Web/JavaScript)
[![License: CC BY-NC-SA 4.0](https://img.shields.io/badge/License-CC%20BY--NC--SA%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by-nc-sa/4.0/)

## View the Live Site

Visit the interactive textbook at: [https://dmccreary.github.io/quantum-computing/](https://dmccreary.github.io/quantum-computing/)

## Overview

This is an interactive intelligent textbook offering **a skeptic's evidence-based guide to why quantum computing may never be economically viable**. It examines quantum computing through the lens of physics constraints, hardware realities, investment risk, cognitive bias, and the sociology of technology hype. The course spans 17 chapters covering everything from the fundamentals of quantum algorithms and hardware platforms to systems thinking, historical parallels, and frameworks for critical technology assessment.

Built using MkDocs Material, which also builds with [Zensical](https://zensical.org/) (the Rust-based successor to MkDocs from the same team), with 52 interactive MicroSims (p5.js, vis-network, Chart.js, Plotly), a 241-concept learning graph with validated dependency structure, MathJax equations, and a custom AI learning mascot — **Fermi the Ferret** — who guides students through skeptical, evidence-based analysis at every step.

The textbook also includes 18 short narrative stories that dramatize the cognitive biases, career incentives, and institutional dynamics that sustain quantum hype — from the grad student who asked the uncomfortable question to the CISO who spent the migration budget too early.

The textbook is designed for upper-division undergraduates, graduate students, technology investors, and policymakers who need structured, rigorous frameworks for evaluating emergent technology claims. It is not anti-quantum — it is pro-evidence.

## Getting Started

### Prerequisites

```bash
pip install mkdocs mkdocs-material   # the established builder
pip install zensical                 # the new one
```

### Clone the Repository

```bash
git clone https://github.com/dmccreary/quantum-computing.git
cd quantum-computing
git checkout main
```

### Build and Serve Locally

This site builds with both MkDocs and [Zensical](https://zensical.org/)
(the Rust-based successor to MkDocs from the Material for MkDocs team),
from the same `mkdocs.yml`:

```bash
# Day-to-day build/serve (faster) -- use the `zensical` conda env
zensical build -s
zensical serve

# Authoritative check -- still catches nav/link issues Zensical doesn't flag yet
mkdocs build --strict

# Serve with live reload (run in a separate terminal)
mkdocs serve
```

Open your browser to `http://localhost:8000/quantum-computing/`

### Deploy to GitHub Pages

Deployment is automatic: a GitHub Actions workflow
(`.github/workflows/docs.yml`) builds the site with `zensical build --clean`
and publishes it via GitHub Pages on every push to `main`. There is no
`gh-pages` branch and no manual deploy step -- `mkdocs gh-deploy` is no
longer used and has no Zensical equivalent.

## Repository Structure

```
quantum-computing/
├── docs/                          # MkDocs source content
│   ├── chapters/                  # 17 chapter directories
│   │   └── NN-chapter-name/
│   │       ├── index.md          # Chapter content with MathJax + admonitions
│   │       ├── quiz.md           # Multiple-choice quiz (Bloom's Taxonomy aligned)
│   │       └── references.md     # Curated references
│   ├── sims/                      # 52 interactive MicroSims
│   │   └── sim-name/
│   │       ├── main.html         # Standalone simulation (p5.js, vis-network, etc.)
│   │       └── index.md          # MkDocs page with iframe embed
│   ├── stories/                   # 18 short narrative stories
│   │   └── story-name/
│   │       └── index.md          # Dramatized case study
│   ├── appendices/               # Supplementary analyses
│   │   ├── claims.md             # Chronological catalog of optimistic QC claims
│   │   ├── breakthroughs-required.md
│   │   ├── palmer-limit.md       # Palmer's Rational Quantum Mechanics analysis
│   │   └── palmer-limit-reaction.md  # Community reaction to Palmer's paper
│   ├── learning-graph/            # 241-concept learning graph
│   │   ├── learning-graph.json   # vis-network format (nodes + edges)
│   │   ├── concept-list.md       # Full concept listing
│   │   └── quality-metrics.md    # Graph validation report
│   ├── img/mascot/                # 7 Fermi the Ferret PNG poses
│   ├── css/
│   │   ├── extra.css             # Layout and iframe styles
│   │   └── mascot.css            # Mascot admonition color styles
│   ├── js/
│   │   └── mathjax.js            # MathJax configuration
│   ├── glossary.md                # 241 ISO 11179-compliant definitions
│   ├── faq.md                     # Frequently asked questions
│   └── course-description.md     # Authoritative source document
├── overrides/
│   └── main.html                  # Theme override for Open Graph metadata
├── hooks/
│   └── mkdocs_serve_warning.py    # Warns when `mkdocs serve` is used instead of `zensical serve`
└── mkdocs.yml                     # Site configuration
```

## Reporting Issues

Found a bug, typo, or have a suggestion? Please report it on GitHub:

[https://github.com/dmccreary/quantum-computing/issues](https://github.com/dmccreary/quantum-computing/issues)

When reporting, include: description of the problem, steps to reproduce, and browser details for MicroSim issues.

## License

This work is licensed under the [Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International License](https://creativecommons.org/licenses/by-nc-sa/4.0/).

**You are free to:** share and adapt the material.
**Under these terms:** Attribution · NonCommercial · ShareAlike

See [license.md](docs/license.md) for full details.

## Acknowledgements

- **[MkDocs](https://www.mkdocs.org/)** — Static site generator for project documentation
- **[Material for MkDocs](https://squidfunk.github.io/mkdocs-material/)** — Responsive theme
- **[Zensical](https://zensical.org)** — the Rust-based successor to MkDocs, built by the Material for MkDocs team, which this project also builds with
- **[p5.js](https://p5js.org/)** — Creative coding library (NYU ITP)
- **[vis-network](https://visjs.org/)** — Network graph visualization
- **[Chart.js](https://www.chartjs.org/)** — Canvas-based charting
- **[Plotly.js](https://plotly.com/javascript/)** — Interactive scientific charts
- **[MathJax](https://www.mathjax.org/)** — LaTeX equation rendering
- **[Claude AI](https://claude.ai)** by Anthropic — AI-assisted content and MicroSim generation
- **[GitHub Pages](https://pages.github.com/)** — Free open source hosting

## Contact

**Dan McCreary**

- LinkedIn: [linkedin.com/in/danmccreary](https://www.linkedin.com/in/danmccreary/)
- GitHub: [@dmccreary](https://github.com/dmccreary)

Questions or collaboration opportunities? Connect on LinkedIn or open an issue on GitHub.
