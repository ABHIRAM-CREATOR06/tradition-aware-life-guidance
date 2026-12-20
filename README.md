<p align="center">
  <img src="assets/banner.jpg" alt="Tradition-Aware Life Guidance — Traditional Jyotisha, transparent methodology, auditable predictions" width="100%" />
</p>

<p align="center">
  <strong>A cautious, structured framework for traditional Jyotisha-based life guidance.</strong>
</p>

<p align="center">
  <a href="#features">Features</a> ·
  <a href="#what-this-project-is-not">Limitations</a> ·
  <a href="#installation">Installation</a> ·
  <a href="#validation">Validation</a> ·
  <a href="#contributing">Contributing</a>
</p>

---

> **Important:** Astrology is not scientifically established as a reliable method for predicting individual life events. This project improves the transparency, consistency and testability of traditional interpretations; it does not establish that those interpretations or predictions are true.

## Overview

**Tradition-Aware Life Guidance** is a Claude-compatible skill/plugin package for working with traditional Jyotisha in a careful and auditable way. It encourages users and assistants to distinguish astronomical calculations, classical interpretive rules, personal inferences and observed outcomes instead of blending them into one confident-sounding prediction.

The framework is designed to make assumptions visible, acknowledge uncertainty, document counter-evidence and evaluate predictions against outcomes without quietly changing the forecast after the fact.

## Features

- **Calculation transparency** — record birth-data provenance, time uncertainty, ephemeris, ayanamsa, node type, house system and dasha conventions.
- **Sensitivity checks** — flag placements, divisional-chart ascendants, nakshatras and dasha boundaries that may change with small birth-time adjustments.
- **Source discipline** — distinguish primary texts, translations, commentaries and modern interpretations; do not invent quotations or verse references.
- **Balanced interpretation** — record supporting factors, counter-evidence, alternative readings and confidence limits.
- **Measurable predictions** — define the predicted outcome, time window, observable success criteria and confidence before the outcome is known.
- **Prospective validation** — freeze forecasts, retain misses and contradictions, and prevent retrospective edits from improving apparent performance.
- **Responsible guidance** — do not use astrology as a substitute for evidence-based medical, legal, financial or other high-stakes advice.

## What this project is not

- It is **not** an ephemeris or chart-calculation engine. Calculations require an appropriate external tool or implementation.
- It is **not** evidence that Jyotisha has scientifically validated predictive power.
- It does **not** guarantee accurate predictions or deterministic life outcomes.
- It is **not** a substitute for professional advice or real-world evidence when making consequential decisions.

## Repository structure

```text
.
├── .claude-plugin/
│   └── plugin.json
├── assets/
│   └── banner.jpg
├── SKILL.md
├── README.md
├── CHANGELOG.md
├── VALIDATION.md
└── PREDICTION-LEDGER-TEMPLATE.md
```

## Installation

Use the skill/plugin installation or import flow supported by your Claude client and provide the packaged ZIP. The package places `SKILL.md` at the root and the plugin manifest at `.claude-plugin/plugin.json`.

For manual installation, preserve this directory structure. Avoid placing `SKILL.md` inside an extra nested folder unless the target client specifically requires it.

## Recommended workflow

1. Provide the recorded birth date, local birth time, birthplace and a realistic uncertainty range.
2. Ask the assistant to state the calculation settings and data sources before interpreting the chart.
3. Request an independent calculation audit when important placements, dates or dasha boundaries disagree.
4. Separate what the chart calculation establishes from what a traditional rule interprets and what the assistant infers.
5. Treat interpretations as hypotheses, not facts. Ask for counter-evidence and plausible alternatives.
6. For prospective testing, write and freeze the prediction ledger before the forecast period.
7. Evaluate every registered prediction, including misses, contradictions and unscorable outcomes.

## Validation

Version **1.5.0** adds stronger source-provenance rules, confidence and uncertainty handling, outcome adjudication, privacy safeguards, tool-transparency requirements and response modes.

The included scenarios in `VALIDATION.md` are manual behavioural tests. They test whether the skill follows its methodological safeguards; they are **not** a benchmark of astrological predictive accuracy. No prospective dataset is included in this release, so predictive accuracy remains **not established**.

See [`VALIDATION.md`](VALIDATION.md) for the test plan and [`PREDICTION-LEDGER-TEMPLATE.md`](PREDICTION-LEDGER-TEMPLATE.md) for a reusable forecast record.

## Contributing

Useful contributions include:

- reproducible calculation fixtures checked against documented reference implementations;
- verified bibliographic references, edition details and page/verse references for classical sources;
- examples that turn vague predictions into measurable outcomes;
- prospective evaluation datasets collected with informed consent and privacy protection;
- bug reports containing the prompt, expected behaviour and observed behaviour.

Do not submit another person's identifiable birth data, private records or sensitive life history. For textual sources, clearly distinguish the primary text, translation, commentary and modern interpretation. Do not add quotations unless their wording and attribution have been verified.

## License

No license is currently included. Until the maintainer adds a license, standard copyright applies and reuse permissions should not be assumed. If you intend to permit broad reuse, choose and add a license explicitly before publishing.

---

<p align="center"><sub>Traditional wisdom, approached with transparency, humility and accountability.</sub></p>
