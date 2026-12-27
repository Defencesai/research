# Defences.ai — Open Research Questions

[![License: Apache 2.0](https://img.shields.io/badge/license-Apache_2.0-00E5FF?style=flat-square&labelColor=05090D)](LICENSE)
[![Defences.ai](https://img.shields.io/badge/Defences.ai-Agentic_AI_Security-00E5FF?style=flat-square&labelColor=05090D)](https://defences.ai)

These are the open research directions **Defences.ai** is actively investigating across agentic AI governance, human-facing security, and precision engineering. **They are directions, not finished claims.** Whenever we publish a method, benchmark, or dataset, it ships here with reproducible code and data.

## AI Agents & Human-Centric Security

| ID | Research Question | Open-Core Starting Point |
| --- | --- | --- |
| **R01** | How far can agent actions be governed by deterministic rules outside the model, and where is a human still essential? | [agent-guardrails](https://github.com/Defencesai/agent-guardrails) · [nexus-gate](https://github.com/Defencesai/nexus-gate) |
| **R02** | How can security guidance be crystal clear to non-experts without sounding more certain than the evidence supports? | [Free Guardians](https://defences.ai/personal/guardians) |
| **R03** | How can operational readiness be measured so that *"we don't know"* is never counted as *"yes"*? | [agent-guardrail-bench](https://github.com/Defencesai/agent-guardrail-bench) · [agent-red](https://github.com/Defencesai/agent-red) |
| **R04** | What operational habits protect families and finance teams from cloned voices, without relying on humans to spot deepfakes? | Open |
| **R05** | How can untrusted content an agent reads be isolated so it never becomes instructions the agent executes? | [prompt-firewall](https://github.com/Defencesai/prompt-firewall) · [rag-poison-guard](https://github.com/Defencesai/rag-poison-guard) |
| **R06** | How much useful security analysis can execute locally or in-browser so private data never leaves the device? | [agent-pii-vault](https://github.com/Defencesai/agent-pii-vault) · [PhishGuard](https://defences.ai/personal/guardians/phishguard) |

## Precision Manufacturing R&D

This programme is led with external manufacturing partners. Defences.ai does not own a factory or accredited laboratory, and all work remains subject to required engineering and regulatory approvals.

| ID | Area | First Question |
| --- | --- | --- |
| **RD-01** | Precision components | Which stack-up method best predicts real fit for low-volume parts? Start with [precision-tolerance-tools](https://github.com/Defencesai/precision-tolerance-tools) |
| **RD-02** | Rugged electronics | Which mix of environmental tests gives early warning on small runs without overstating operational life? |
| **RD-03** | Materials & testing | How can verifiable test records follow a material batch from mill to final assembly? |
| **RD-04** | Research partnerships | How should problem statements, roles, and evidence standards be agreed before collaborative work begins? |

## Participate

Open an issue with a research question, counter-example, or citation. For institutional or industry partnerships, reach out via [defences.ai/contact](https://defences.ai/contact) or [info@defences.ai](mailto:info@defences.ai).

> **Important:** Never post controlled, classified, export-restricted, or customer-confidential material. Everything in this repository is public worldwide.

---

## Defences.ai Enterprise & Nexus Runtime

This repository is part of the **Defences.ai Open-Core Security Stack** ([github.com/Defencesai](https://github.com/Defencesai)) — 18 zero-dependency, Apache-2.0 security engines, benchmarks, and governance tools for autonomous AI.

- **Free & Open-Core:** Single-node libraries, CLI tools, and public benchmarks live here under Apache-2.0.
- **Defences.ai Enterprise & Nexus Runtime Pro:** Multi-agent fleet policy control, SOC2 / ISO-42001 / EU AI Act compliance packs, 250+ enterprise red-team probe packs, and managed SIEM/SOAR streaming.

**Website:** [https://defences.ai](https://defences.ai) · **Enterprise & Security Lab:** [info@defences.ai](mailto:info@defences.ai)
