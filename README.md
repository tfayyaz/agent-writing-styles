# agent-writing-styles

This README lists popular writing styles, information architecture patterns, and structure formats by deliverable category.

## Data Related Benchmark Explanation Guide

| Style / Structure | History | Inventor / Originator | Pros | Cons |
|---|---|---|---|---|
| CRISP-DM Benchmark Narrative | Emerged in late 1990s for data mining process documentation. | CRISP-DM consortium (Daimler-Benz, SPSS, NCR, etc.) | Clear lifecycle framing; easy stakeholder alignment. | Can feel heavyweight for fast iterations. |
| Scientific IMRaD Benchmark Write-up | Standardized over 20th century in scientific publishing. | Broad academic community (journal-led standard) | Rigorous and testable; familiar to technical readers. | Less accessible to non-technical audiences. |
| Benchmark Card (model/data card style) | Popularized in 2018–2021 for responsible AI reporting. | Google/academic ML governance community | Compact, transparent assumptions and caveats. | Limited narrative depth for nuanced tradeoffs. |
| Hypothesis-Driven Analysis Memo | Became common in product analytics and experimentation teams. | Consulting + analytics practice (McKinsey/Bain style memos) | Action-oriented; ties metrics to decisions. | Risks bias toward initial hypothesis. |
| KPI Tree + Metric Decomposition Guide | Grew from business intelligence and Six Sigma practice. | BI and operations excellence teams | Shows causality and metric relationships clearly. | Can oversimplify nonlinear effects. |

## Data Related Benchmark Report

| Style / Structure | History | Inventor / Originator | Pros | Cons |
|---|---|---|---|---|
| Gartner-style Comparative Matrix Report | Became mainstream in analyst reports in 1990s–2000s. | Gartner analyst methodology | Fast cross-vendor comparison. | Ranking can hide context-specific fit. |
| Forrester Wave-style Evaluation Report | Standardized in analyst ecosystem for enterprise buyers. | Forrester Research | Strong criteria transparency and weighting. | Can be expensive/time-bound and quickly dated. |
| TPC Benchmark Report Format | Formalized for database/system benchmarks since 1988. | Transaction Processing Performance Council (TPC) | High reproducibility and auditability. | Narrow scope may miss real-world variability. |
| Kaggle-style Leaderboard Report | Popular from 2010s in open ML competitions. | Kaggle community | Encourages measurable progress and baselines. | Leaderboard overfitting risk. |
| Executive Data Benchmark Deck | Matured in enterprise BI reporting workflows. | Corporate strategy/BI teams | Digestible for leadership decisions. | May omit methodological detail. |

## LLM/Agent Related Benchmark Explanation Guide

| Style / Structure | History | Inventor / Originator | Pros | Cons |
|---|---|---|---|---|
| HELM-style Scenario Method Guide | Introduced 2022 for holistic LLM evaluation. | Stanford CRFM (HELM) | Broad coverage across scenarios and metrics. | Setup complexity is high. |
| Prompt Suite Specification Guide | Evolved with prompt engineering practice (2022+). | Open LLM ops community | Reusable prompt taxonomy and reproducibility. | Fragile to model updates/version drift. |
| Agent Task Graph Explanation | Emerged with tool-using agents in 2023+. | Agent framework communities (LangChain/AutoGen users) | Clarifies multi-step agent behavior. | Can be verbose and hard to maintain. |
| Safety & Red-Team Protocol Guide | Scaled with model safety operations in 2022+. | AI safety orgs and platform providers | Surfaces misuse and alignment risks early. | Difficult to make exhaustive. |
| Evals Registry README Pattern | Popular in open-source eval repos. | OpenAI Evals + OSS eval communities | Standardized test catalog and contribution flow. | Can become stale without governance. |

## LLM/Agent Related Benchmark Report

| Style / Structure | History | Inventor / Originator | Pros | Cons |
|---|---|---|---|---|
| MMLU-style Score Report | Introduced 2020 for multitask language understanding. | Hendrycks et al. | Widely recognized quantitative baseline. | Limited reflection of agentic real-world tasks. |
| BIG-bench/BIG-bench Hard Report | Community benchmark suite from early 2020s. | Google + broad research collaborators | Diverse tasks; identifies capability edges. | Heterogeneous task quality and drift. |
| SWE-bench Report | Introduced for software issue-resolution evaluation. | Princeton-led SWE-bench authors | Practical coding-task realism. | Repository/sample bias and tooling sensitivity. |
| Arena Elo Results Report | Popularized by crowdsourced model comparisons. | LMSYS Chatbot Arena | Human preference signal at scale. | Pairing/population bias possible. |
| AgentOps Reliability Report | Emerged with production agent monitoring. | AgentOps/MLOps industry practice | Tracks latency, cost, success over time. | Requires strong telemetry discipline. |

## Technical Report

| Style / Structure | History | Inventor / Originator | Pros | Cons |
|---|---|---|---|---|
| IEEE Technical Report Format | Developed through engineering publication standards. | IEEE community | Formal rigor and citation discipline. | Can be dense for business readers. |
| RFC-style Technical Report | Originated in ARPANET era (1969 onward). | IETF/Internet pioneers (Steve Crocker et al.) | Clear numbered sections and change traceability. | Heavy process for small teams. |
| Whitepaper Format | Common in enterprise technology marketing since 1980s. | Vendor marketing + analyst relations teams | Good for thought leadership and education. | May become promotional vs objective. |
| Incident Postmortem Report | Standardized through SRE/DevOps culture. | Google SRE and ops communities | Strong learning and prevention focus. | Requires blameless culture maturity. |
| Architecture Decision Record (ADR) Bundle | Popularized in agile architecture practices. | ThoughtWorks and software architecture community | Captures decisions and rationale concisely. | Fragmentation across many small records. |

## Industry Research Report

| Style / Structure | History | Inventor / Originator | Pros | Cons |
|---|---|---|---|---|
| Market Landscape Report | Longstanding analyst/consulting standard. | Strategy consulting + analyst firms | Broad market context and segmentation. | Can stay high-level, less actionable. |
| PESTLE Research Report | Adopted widely in strategic planning since 1960s. | Strategic management academia | Comprehensive macro-environment scan. | Weak on execution details. |
| Porter Five Forces Report | Introduced in 1979. | Michael Porter (Harvard) | Strong industry structure lens. | Less suited to fast digital platform shifts. |
| Jobs-to-be-Done Insight Report | Developed through innovation research. | Clayton Christensen / JTBD practitioners | User-outcome centric and practical. | Method variance across practitioners. |
| Delphi Expert Consensus Report | Originated in RAND forecasting work (1950s). | RAND Corporation | Structured expert synthesis under uncertainty. | Time-consuming and panel-dependent. |

## Software/Cloud/Tech Docs and Guides

| Style / Structure | History | Inventor / Originator | Pros | Cons |
|---|---|---|---|---|
| Diátaxis Documentation Framework | Proposed to separate docs by user intent. | Daniele Procida | Clear taxonomy (tutorial/how-to/reference/explanation). | Migration from legacy docs can be hard. |
| Docs-as-Code Handbook | Grew with Git workflows in 2010s. | DevOps/open-source communities | Versioned, reviewable, automatable docs. | Contributor barrier for non-technical writers. |
| Runbook / Playbook Guide | Evolved in IT operations and NOC practice. | Ops/SRE communities | Fast operational response and repeatability. | Can rot quickly without maintenance. |
| API Reference (OpenAPI-first) | Matured with REST tooling ecosystem. | Swagger/OpenAPI initiative | Machine-readable + human-readable consistency. | Weak on conceptual onboarding alone. |
| Quickstart + Deep Dive Split | Common in cloud developer education. | Cloud platform documentation teams | Great onboarding and progressive complexity. | Risk of duplicated instructions. |

## Software Spec/PRD

| Style / Structure | History | Inventor / Originator | Pros | Cons |
|---|---|---|---|---|
| Classic PRD (Objectives/Requirements) | Product management staple since 1990s. | Enterprise product org practice | Clear scope and acceptance basis. | Can become static/overly long. |
| Amazon Press Release + FAQ | Internal narrative technique from 2000s. | Amazon product culture | Customer-backward clarity. | Not enough low-level implementation detail by itself. |
| Lean Product Canvas Spec | Startup-era adaptation of lean methods. | Ash Maurya | Fast alignment on problem/solution fit. | Too lightweight for regulated contexts. |
| User Story Mapping Spec | Agile backlog structuring method. | Jeff Patton | Excellent release slicing and flow visibility. | Can miss non-functional requirements. |
| Shape Up Pitch + Bets Spec | Product shaping approach from 2019 book. | Basecamp (37signals) | Timeboxed focus and appetite constraints. | Less optimal for dependency-heavy orgs. |

## UX/UI Journey Report for Apps

| Style / Structure | History | Inventor / Originator | Pros | Cons |
|---|---|---|---|---|
| Customer Journey Map Report | Service design practice expanded since 1990s. | CX/service design community | End-to-end experience visibility. | Can be subjective without data grounding. |
| Heuristic Evaluation Report | Developed in usability engineering (1990s). | Jakob Nielsen and Nielsen Norman Group practice | Fast expert-driven issue discovery. | Misses context-specific user behaviors. |
| Jobs Flow + Task Analysis Report | Human factors and UX research lineage. | HCI research community | Detailed task-level friction insights. | Labor-intensive synthesis. |
| Funnel + Event Analytics UX Report | Product analytics standard in mobile/web era. | Growth/product analytics teams | Quantifies drop-offs and impact. | Tells what, not always why. |
| Mixed-Method UX Research Readout | Matured with modern UX research ops. | UX research community | Balances quant and qual evidence. | Coordination overhead across methods. |

## Additional Relevant Category: AI Safety & Governance Report

| Style / Structure | History | Inventor / Originator | Pros | Cons |
|---|---|---|---|---|
| NIST AI RMF-aligned Report | Released 2023 for AI risk management. | NIST | Policy-friendly and risk-structured. | Can feel abstract for engineering teams. |
| Model Card Governance Report | Introduced 2019 in responsible AI literature. | Google Research (Mitchell et al.) | Transparent model limitations and intended use. | Needs disciplined updates to stay useful. |
| System Card Report | Expanded for end-to-end AI system transparency. | Major AI labs safety teams | Captures deployment context and mitigations. | Hard to keep concise and complete. |
| Red-Team Findings Report | Formalized in security and AI safety workflows. | Security/AI red-team communities | Actionable adversarial risk insights. | Coverage is never exhaustive. |
| Compliance Control-Mapping Report | Adapted from enterprise GRC practices. | Governance, Risk, and Compliance teams | Bridges legal/policy and technical controls. | Can become checklist-driven. |

## Additional Relevant Category: Experimentation & A/B Testing Report

| Style / Structure | History | Inventor / Originator | Pros | Cons |
|---|---|---|---|---|
| Classical A/B Test Report | Web experimentation mainstream since 2000s. | Growth and analytics communities | Statistically grounded decision support. | Misuse of p-values/common pitfalls. |
| CUPED-enhanced Experiment Report | Published for variance reduction in 2013. | Microsoft Research (Deng et al.) | Improves sensitivity with less traffic. | Added methodological complexity. |
| Sequential Testing Report | Rooted in 1940s sequential analysis; revived in online testing. | Abraham Wald; modern experimentation platforms | Faster decisions with controlled error rates. | Requires strict stopping-rule discipline. |
| Quasi-Experiment Causal Report | Common where randomization is infeasible. | Econometrics and causal inference community | Practical for real-world constraints. | Strong assumptions can fail silently. |
| Experiment Registry Report | Inspired by clinical preregistration norms. | Open science + product experimentation governance | Reduces p-hacking and hindsight bias. | Extra process overhead for teams. |

## Additional Relevant Category: Security Architecture & Threat Modeling Report

| Style / Structure | History | Inventor / Originator | Pros | Cons |
|---|---|---|---|---|
| STRIDE Threat Model Report | Introduced in Microsoft SDL era. | Microsoft (Praerit Garg, Loren Kohnfelder et al.) | Structured threat enumeration. | Can miss business-logic abuse cases. |
| PASTA Risk-centric Security Report | Developed for attacker-centric analysis. | Tony UcedaVelez and security practitioners | Strong linkage to business risk. | More time-intensive than lightweight methods. |
| ATT&CK Mapping Report | Public framework launched 2015+. | MITRE | Shared adversary behavior vocabulary. | Mapping effort can be heavy. |
| Zero Trust Architecture Assessment | Rose with modern perimeterless security models. | John Kindervag/Forrester, later standards bodies | Clear identity-centric control framing. | Implementation can be costly and gradual. |
| Incident Readiness & Tabletop Report | Borrowed from resilience and IR operations. | CERT/enterprise SOC practice | Improves preparedness and coordination. | Scenario realism varies by facilitator. |
