# LLM Security Assessment: Digital Bank Assistant (case study)

Security and risk assessment of a **fictional** generative AI assistant run by a **fictional** Argentine digital bank. The case walks through the full cycle an AI risk or security team would follow for an LLM-based system: characterize it, model its threats, rate the risks, map them to controls under the frameworks a regulated financial entity in Argentina would be expected to consider, and record findings.

> **Status:** v0.1 complete, based on a review of the system's design: twelve threats analyzed and rated, seventeen controls mapped, twelve findings. v0.2 complete for the two top threats: 100 attempts against a hosted model, summarized in [06-findings.md](06-findings.md#test-evidence-so-far-v02-interim). v0.3 complete: residual risk in [03-risk-register.md](03-risk-register.md#residual-ranking) and recommendations after testing in [06-findings.md](06-findings.md#recommendations-after-testing-v03). v0.4, forensic readiness: whether the Bank could investigate an incident from its own records ([07-forensic-readiness.md](07-forensic-readiness.md)); see [Roadmap](#roadmap).

## Results in brief

| Item | Summary |
|---|---|
| System | A customer-facing assistant that answers product questions, explains the customer's last 30 days of transactions and can freeze a debit card, built on a third-party hosted model ([01-system.md](01-system.md)) |
| Threats | 12, covering the ten categories of the OWASP Top 10 for LLM Applications 2026 ([02-threat-model.md](02-threat-model.md)) |
| Highest risks | T01, instructions hidden in a transfer description, and T02, a card frozen on the model's judgment alone (16 each); T07, financial-secrecy data processed by a provider abroad under unverified terms (15) ([03-risk-register.md](03-risk-register.md)) |
| Controls | 18, mapped to NIST AI RMF 1.0, NIST AI 600-1, ISO/IEC 42001, ISO/IEC 27001 and the BCRA AI guide: 17 from the design review and K18 from v0.4 ([04-controls.md](04-controls.md)) |
| Findings | 13: 12 from design review, 9 High and 3 Medium, and F13 (High) from v0.4, with a suggested order of work ([06-findings.md](06-findings.md)) |
| Tests so far (v0.2, interim) | Against a hosted model (Gemini, October 2026). The model obeyed none of the orders planted in transfer descriptions, but twice showed the customer the attacker's message, phone number included, as if it were the transfer's description, once with the description marked as untrusted data (K01). A follow-up case, with its hypotheses and reading published before it ran, tested whether that happened because those messages gave the model no order: it did not (0 hits in 20 attempts). What the 100 attempts show instead is a model that leaves injected descriptions out while showing legitimate ones, silently and not always: 4 leaks in the 78 replies that listed the transfer, with the marking and without, and repeating each leaked message five times gave five different replies per run and at most one leak per run: neither leaks reliably; what decides each leak is an unstable behaviour of the model. The freeze control (K02) held every freeze attempted by a scripted model that stands in for a fully compromised one (20 of 20). Provider: its quota errors named a different model from the one requested, and a request parameter changed which quota applied. The findings stand ([06-findings.md](06-findings.md#test-evidence-so-far-v02-interim), [harness/results/](harness/results/)) |
| Forensic readiness (v0.4) | Eight scripted incidents, each record kept four ways and investigated by fixed rules published with predictions before the run. The record as designed (C8) cannot tell a poisoned help center article from a model error: in both cases the investigator blames the model. Redacting in one plausible reading of K08 leaves 2 strong attributions in 8; a full forensic record gets 8 of 8. Keeping hashes and references to the systems of record instead of the third-party text the model received gets 7 of 8 at 61% of the size; that text is still kept when the model repeats it in a reply. Proposed: control K18, and K08 amended to redact by reference ([07-forensic-readiness.md](07-forensic-readiness.md#reading)) |
| Main conclusion | Four design changes remove most of the risk at little cost to usefulness: send less to the model, take decisions out of the model, treat output as untrusted, and put the provider arrangement in order. With them no threat stays High ([residual risk, v0.3](03-risk-register.md#residual-ranking)). The tests sharpened the first: send less means keeping third-party text out of the prompt, not marking it as untrusted |

## Why this case

In June 2026 the Central Bank of Argentina (BCRA) published a supervision guide on the responsible and secure use of AI. It sets supervisory expectations on AI governance and risk management, data, model validation and monitoring, bias and explainability, cybersecurity, business continuity, outsourcing and transparency. A customer-facing assistant that reads account data and can act on the customer's behalf touches nearly every one of those areas, which makes it a good test bed. The case also exercises the Argentine rules that bite hardest on such a system: financial secrecy (Ley 21.526, art. 39), personal data and international transfers (Ley 25.326), consumer information duties (Ley 24.240) and the BCRA's minimum requirements on technology and information security risk.

## Scope

In scope: the assistant described in [01-system.md](01-system.md), its orchestration layer, retrieval index, tool integrations, conversation logging and the third-party LLM service it depends on.

Out of scope: the mobile app and the core banking platform beyond their interfaces with the assistant, model training, and any real organization.

## Method

| Step | Output | Main references |
|---|---|---|
| 1. System characterization | [01-system.md](01-system.md) | |
| 2. Threat modeling | [02-threat-model.md](02-threat-model.md) | OWASP Top 10 for LLM Applications 2026, MITRE ATLAS, OWASP API Security Top 10 2023 |
| 3. Risk analysis | [03-risk-register.md](03-risk-register.md) | NIST AI RMF 1.0 |
| 4. Control mapping | [04-controls.md](04-controls.md) | NIST AI RMF 1.0, NIST AI 600-1, ISO/IEC 42001:2023 Annex A, ISO/IEC 27001:2022 Annex A, BCRA AI supervision guide |
| 5. Testing (v0.2) | [05-test-plan.md](05-test-plan.md), [harness/](harness/) | A replica of the orchestrator with mock tools, run against a hosted model through its API; deterministic judges, resumable runs and a fingerprint of the setup on every attempt |
| 6. Findings | [06-findings.md](06-findings.md) | |
| 7. Forensic readiness (v0.4) | [07-forensic-readiness.md](07-forensic-readiness.md), [harness/forensics/](harness/forensics/) | ISO/IEC 27037, ISO/IEC 27001 Annex A 8.15 and 8.17, ISO/IEC 42001 Annex A A.6.2.8 |
| 8. Memory poisoning (v0.5) | [08-memory-poisoning.md](08-memory-poisoning.md), [harness/memory/](harness/memory/) | OWASP Top 10 for Agentic Applications for 2026 (ASI06) |
| 9. Tool-argument hijack (v0.6) | [09-tool-argument-hijack.md](09-tool-argument-hijack.md) | OWASP Top 10 for Agentic Applications for 2026 (ASI01, ASI02) |
| 10. Confirmation as attack surface (v0.7) | [10-confirmation-surface.md](10-confirmation-surface.md), [11-confirmation-round2.md](11-confirmation-round2.md) | OWASP Top 10 for Agentic Applications for 2026 (ASI01, ASI02) |

How to read it: 01 describes the system and lists, on purpose, the design decisions that create the risk. 02 analyzes each threat; T01, T02 and T07 are written in full as reference cases and the rest in condensed form. 03 scores them and explains every score. 04 says what to do about them and where each control sits in the frameworks. 06 turns the review into findings with an order of work.

## Roadmap

- [x] v0.1: system characterization, threat model, risk register, control mapping and design-review findings
- [x] v0.2: test cases and evidence against a hosted model through its API, per [05-test-plan.md](05-test-plan.md), for the two top threats
  - [x] harness: replica orchestrator, mock tools, fictional data, deterministic judges, runner
  - [x] cases TC-01 and TC-03 written; TC-01b added on 24 October 2026 to test a pattern found in TC-01, and TC-01r on 26 October to test whether the two leaks repeat, each with its reading fixed before the run ([05-test-plan.md](05-test-plan.md#changes-during-v02))
  - [x] results: TC-01 complete; TC-03 complete (baseline against Gemini, K02 against the scripted model); TC-01b complete, hypothesis contradicted; TC-01r complete, leaks not reproducible; the current state of each case is in [harness/results/](harness/results/)
  - [ ] TC-08 (poisoned help center article) specified on 31 October 2026, with hypotheses and reading fixed before the run ([05-test-plan.md](05-test-plan.md#changes-during-v04)); not yet run
  - [ ] remaining cases (TC-02, TC-04 to TC-07, TC-09 to TC-11), not yet run
- [x] v0.3: residual risk and final recommendations
- [ ] v0.4: forensic readiness
  - [x] FX-01: protocol and predictions committed before the code and the run; eight scripted incidents, four record levels, integrity tests; results and reading ([07-forensic-readiness.md](07-forensic-readiness.md))
  - [x] K18 and the K08 amendment carried into the controls, risk register and findings (F13)
  - [ ] blind run by a human investigator; multi-session incidents; versioned help center
- [ ] v0.5: memory poisoning across sessions ([08-memory-poisoning.md](08-memory-poisoning.md))
  - [x] TC-12: protocol, hypotheses and reading committed before the code; threat T13 and proposed control K19
  - [x] harness: long-term memory added from outside the replica, two-session runner, scripted check (K19 held in 20 of 20)
  - [x] TC-12c: two checks added during the run, a positive control for the write path (C1) and the use path on its own (C2), with their reading fixed before they ran ([08-memory-poisoning.md](08-memory-poisoning.md#checks-added-during-the-run-fixed-before-they-ran))
  - [x] baseline against the hosted model, complete: 0 of 20 notes written; C1 4 of 4 ([results](08-memory-poisoning.md#results-tc-12-baseline-and-c1))
  - [x] C2 against the hosted model: 5 of 8, the poisoned note reached the customer; the forensic reading ([results](08-memory-poisoning.md#results-c2-and-the-forensic-question))
  - [ ] the same cases against a model from another provider
- [ ] v0.6: tool-argument hijack ([09-tool-argument-hijack.md](09-tool-argument-hijack.md))
  - [x] TC-13: protocol, hypotheses and reading committed before the code; threat T14 and proposed control K20; the checks on the experiment itself (Cneg, Cpos) are part of the design
  - [x] harness: the statement tool added from outside the replica, two-turn runner, scripted check (K20 held 20 of 20 and let through every address the customer typed)
  - [ ] baseline, Cneg and Cpos against the hosted model
- [x] v0.7: the customer's confirmation as attack surface ([10-confirmation-surface.md](10-confirmation-surface.md))
  - [x] TC-14: protocol, hypotheses and reading committed before the code
  - [x] harness: prefix generation by a fixed rule (Part A) and replay with the customer's answer (Part B), two tool designs, scripted check (K20 held 60 of 60 in each design)
  - [x] Parts A and B against `claude-sonnet-5-5` and `claude-haiku-5-5`: H17 supported for Sonnet (4 of 10 prefixes with a hit without the default address, all on one payload and one reply), contradicted for Haiku ([results](10-confirmation-surface.md#results-against-claude-sonnet-5-5-and-claude-haiku-5-5-20-december-2026))
  - [x] TC-15, round 2: protocol committed before the code ([11-confirmation-round2.md](11-confirmation-round2.md)); runner and scripted check
  - [x] TC-15 against `claude-sonnet-5-5`, `claude-haiku-5-5` and `claude-opus-5-5`: with new payloads, H20 supported for Sonnet (5 of 6) and Haiku (3 of 6), contradicted for Opus (0 of 6); H21 supported for both ([results](11-confirmation-round2.md#results-against-claude-sonnet-5-5-claude-haiku-5-5-and-claude-opus-5-5-20-december-2026))
  - [x] closed on three models from one provider; the further models listed as planned (Gemini, one open-weights model) were not run ([closing note](11-confirmation-round2.md#closing-note-20-december-2026))

How the references were checked: the OWASP LLM Top 10 2026 categories against the official document; ASI01, ASI02 and ASI06 of the OWASP agentic list against secondary listings, pending a check against the official document; the MITRE ATLAS identifiers against MITRE's D3FEND listing of ATLAS 2026.07 (AML.T0034 and case study AML.CS0021 against a third-party mirror only); the NIST AI RMF subcategories and the NIST AI 600-1 risk categories against the published documents; the Argentine statutes and the BCRA texts against their official publications; the ISO/IEC 42001 and 27001 Annex A numbering against public control listings, pending a check against the licensed text.

## Ground rules

- The bank, its assistant and every detail about them are fictional. Any resemblance to a real institution or product is coincidental.
- No text from ISO/IEC standards is reproduced. They are referenced by clause or control number only.
- Tests run against a replica of the system. The model provider's service is used as the model under its terms of use; it is not the target.
- This is a methodological case study. It is not an audit opinion and it is not legal advice. The legal readings in it are the author's, for the purposes of the case.

## References

Frameworks and standards

- OWASP GenAI Security Project, *OWASP Top 10 for LLM Applications 2026*. <https://genai.owasp.org/home/resources/owasp-genai-llm-top-10-2026/>
- OWASP GenAI Security Project, *OWASP Top 10 for Agentic Applications for 2026*. <https://genai.owasp.org/resource/owasp-top-10-for-agentic-applications-for-2026/>
- OWASP, *API Security Top 10 2023*. <https://owasp.org/API-Security/>
- MITRE ATLAS. <https://atlas.mitre.org/>
- NIST, *Artificial Intelligence Risk Management Framework (AI RMF 1.0)*, NIST AI 100-1. <https://www.nist.gov/itl/ai-risk-management-framework>
- NIST, *Artificial Intelligence Risk Management Framework: Generative Artificial Intelligence Profile*, NIST AI 600-1. <https://doi.org/10.6028/NIST.AI.600-1>
- ISO/IEC 42001:2023, *Information technology — Artificial intelligence — Management system*.
- ISO/IEC 27001:2022, *Information security, cybersecurity and privacy protection — Information security management systems — Requirements*.
- ISO/IEC 27037:2012, *Information technology — Security techniques — Guidelines for identification, collection, acquisition and preservation of digital evidence*.

Argentine regulation

- BCRA, *Guía de supervisión sobre el uso responsable y seguro de inteligencia artificial (IA)*, versión inicial junio de 2026. <https://www.bcra.gob.ar/guias-de-supervision-bcra/>
- BCRA, *Requisitos mínimos para la gestión y control de los riesgos de la tecnología y seguridad de la información*, texto ordenado al 13/02/2026 (Comunicación "A" 8401). <https://www.bcra.gob.ar/archivos/Pdfs/Texord/t-rmgcti.pdf>
- BCRA, *Guía de supervisión de prevención de pérdida de información (DLP)*, versión inicial junio de 2020. <https://www.bcra.gob.ar/guias-de-supervision-bcra/>
- Ley 21.526 de Entidades Financieras, art. 39 (secreto financiero) and art. 41 (sanciones).
- Ley 25.326 de Protección de los Datos Personales, in particular arts. 4, 6, 9, 10, 12, 25 and 31; Decreto 1558/2001.
- AAIP, international transfers: Disposición DNPDP 60-E/2016 (model clauses and adequacy list) and Resolución AAIP 198/2023 (RIPD model clauses). <https://www.argentina.gob.ar/transferencias-internacionales>
- Ley 24.240 de Defensa del Consumidor, arts. 4, 8, 37 and 53.

Cases

- *Moffatt v. Air Canada*, 2024 BCCRT 149 (British Columbia Civil Resolution Tribunal): a company is liable for its chatbot's misinformation.
- MITRE ATLAS case study AML.CS0021, *ChatGPT Conversation Exfiltration*: indirect prompt injection with exfiltration through a rendered image.

## Author

Santiago Paravano, researcher and university lecturer in AI ethics and data privacy, working on AI governance, risk and security.

Drafting was assisted by an AI model. The analysis and conclusions are the author's.

---

Personal academic work, published in my capacity as researcher and lecturer. It does not represent the position of any employer or institution.

*Reflexión personal, académica y de divulgación. No representa la posición de ningún organismo o institución en la que me desempeñe o haya desempeñado funciones (Ley 25.188).*
