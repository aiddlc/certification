# Product Track Conformance Criteria

*Normative for Product Track certification. All "must" statements are requirements.*
*Spec reference: AIDDLC Standard v1.0, Section 6 — Product Track*

---

## Overview

Product Track Conformance validates that an organisation has implemented the AIDDLC Product Track for an AI-powered product feature, covering all four phases: Discover, Prototype, Deploy, and Scale.

Product Track Conformance may be achieved independently of Engineering Track Conformance, or in combination with it.

---

## 1. Role Assignment

**1.1** The following roles must be assigned for a Product Track implementation:
- Intent Authority (defines the product problem and approves gate decisions)
- AI Supervisor (directs, monitors, and validates AI behaviour throughout)
- Technical Authority (owns model selection and technical implementation decisions)
- Domain Expert (validates domain-specific quality and user appropriateness)

**1.2** A Compliance Officer must be assigned for Product Track implementations in regulated industries.

**Evidence**: Stakeholder Map showing role assignments for the Product Track implementation.

---

## 2. Phase PT-1: Discover

**2.1** The following artifacts must be produced in Phase PT-1:
- Problem Statement (approved by Intent Authority)
- AI Capability Map (documents what AI can and cannot do in this context)
- Model Selection Record (documents evaluated models and selection rationale)
- Regulatory Pre-Assessment

**2.2** The Model Selection Record must document:
- The candidate models evaluated
- The evaluation criteria used (capability, cost, compliance, latency)
- The selected model and the rationale for selection
- The rejections and the reasons for rejection

**2.3** Gate criteria for PT-1 must be met and documented:
- Problem-AI fit validated with evidence that AI adds value versus rule-based or fully human approach
- Model selected and rationale documented in Model Selection Record
- Regulatory obligations identified

**Evidence**: Phase PT-1 Context Package or equivalent documentation.

---

## 3. Phase PT-2: Prototype

**3.1** The following artifacts must be produced in Phase PT-2:
- Prototype Evaluation Report
- Prompt Architecture Document
- UX Validation Findings
- Quality Baseline Metrics

**3.2** The minimum quality threshold (a gate criterion) must have been defined in Phase PT-1 and applied to evaluate the prototype in Phase PT-2.

**3.3** UX validation must have been conducted with representative users — not only with technical team members.

**3.4** Gate criteria for PT-2 must be met and documented:
- Prototype meets the minimum quality threshold defined in PT-1
- UX validation completed with representative users
- Prompt architecture documented
- Decision to proceed to full build explicit and approved by Intent Authority

**Evidence**: Prototype Evaluation Report, UX Validation Findings, gate documentation.

---

## 4. Phase PT-3: Deploy

**4.1** The following artifacts must be produced in Phase PT-3:
- A/B Test Design
- Feedback Loop Specification
- AI Metrics Dashboard Specification
- Human Oversight Protocol (required for regulated implementations; strongly recommended for all)

**4.2** Feedback loops must be instrumented and active at deployment — not planned for a future sprint.

**4.3** AI-native metrics must be defined and measurable. Standard SaaS metrics alone (DAU, conversion, NPS) do not satisfy this requirement.

**4.4** Gate criteria for PT-3 must be met and documented:
- A/B test framework active
- Feedback loops instrumented
- AI-native metrics defined and measurable
- Human oversight protocol in place for high-stakes outputs

**Evidence**: A/B Test Design, Feedback Loop Specification, AI Metrics Dashboard Specification.

---

## 5. Phase PT-4: Scale

**5.1** The following artifacts must be produced in Phase PT-4:
- Value Realisation Report
- Token ROI Analysis
- Model ROI Report
- Scaling Decision Record

**5.2** The Token ROI Analysis must show a positive Token ROI before scaling is approved.

**5.3** The Scaling Decision Record must include approval from the Intent Authority.

**5.4** Gate criteria for PT-4 must be met and documented:
- Positive Token ROI demonstrated
- Scaling decision approved by Intent Authority
- Infrastructure capacity plan for scaled operation complete

**Evidence**: Value Realisation Report, Token ROI Analysis, Scaling Decision Record.

---

## Summary Evidence Requirements

| Evidence | Required for Certification |
|---|---|
| Completed self-assessment checklist (Product Track sections) | Yes |
| Phase PT-1 artifacts (all four) | Yes |
| Phase PT-2 artifacts (all four) | Yes |
| Phase PT-3 artifacts (all four) | Yes |
| Phase PT-4 artifacts (all four) | Yes |
| Gate documentation — all four phases | Yes |
| Model Selection Record | Yes |
| Token ROI Analysis | Yes |

---

*Product Track Conformance Criteria · AIDDLC Standard v1.0 · 10QBIT Technologies*
