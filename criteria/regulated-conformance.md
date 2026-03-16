# Regulated Conformance Criteria

*Normative for regulated industry certification. All "must" statements are requirements.*
*Spec reference: AIDDLC Standard v1.0, Section 9.2 — Regulated Conformance*

---

## Overview

Regulated Conformance is the higher conformance level, for implementations in regulated industries. It extends Engineering Track Conformance with requirements designed to meet the audit, evidence, and accountability obligations of regulated environments.

**Applicable contexts include**:
- Healthcare: CQC-registered providers, MHRA Software as a Medical Device, GPhC-registered pharmacies
- Financial services: FCA-authorised firms and their material technology suppliers
- Pharmaceutical: MHRA-regulated manufacturers and distributors
- Any context subject to GDPR Article 35 (high-risk processing requiring DPIA)
- EU AI Act high-risk AI systems (Annex III)
- HIPAA covered entities and their business associates

If you are uncertain whether Regulated Conformance applies to your implementation, apply Engineering Track Conformance first. The Architectural Board will advise if the evidence indicates regulated context.

---

## R.1 Role Independence

**R.1.1** The Compliance Officer role must be held by an individual who does not also hold the Technical Authority role. These roles must be independent in all regulated implementations.

**R.1.2** The rationale for this requirement: the Compliance Officer must be able to block deployment on compliance grounds. If the Compliance Officer also holds Technical Authority, there is a conflict of interest that undermines the gate function.

**R.1.3** A joint Compliance Officer arrangement (where the role is shared between, for example, an internal operations lead and external legal counsel) is permitted, but both individuals must be named and their respective responsibilities documented.

**R.1.4** For implementations subject to MHRA Software as a Medical Device guidance: the Compliance Officer must have documented competence in the applicable MHRA framework. A qualification, training record, or demonstrated track record must be evidenced.

**Evidence**: Stakeholder Map showing Compliance Officer role holder(s) as distinct from Technical Authority. Competence documentation if MHRA SaMD in scope.

---

## R.2 Compliance Matrix

**R.2.1** A Compliance Matrix must be produced as a Phase 1 required artifact. The Compliance Matrix is not optional for Regulated Conformance implementations.

**R.2.2** The Compliance Matrix must identify, for each applicable regulation:
- The specific obligations that apply to this implementation
- The AIDDLC phase and artifact where each obligation is evidenced
- The named role holder accountable for each obligation
- The current status at time of Phase 1 completion

**R.2.3** The Compliance Matrix must be reviewed and approved by the Compliance Officer before Phase 1 gate passage.

**R.2.4** The Compliance Matrix must be updated at each subsequent phase gate to reflect the current compliance posture. Compliance Officers must confirm the Compliance Matrix status as part of their gate sign-off.

**R.2.5** The Compliance Matrix may serve as the organisation's Records of Processing Activities (ROPA) for GDPR Article 30 purposes if it is structured to contain all required ROPA content.

**Evidence**: Compliance Matrix from Phase 1, with update history through to Phase 7.

---

## R.3 Pre-Deployment Compliance Sign-Off

**R.3.1** A written Compliance Sign-off must be obtained from the Compliance Officer before Phase 7 deployment begins.

**R.3.2** The Compliance Sign-off must be a formal, signed document. An email is acceptable if the email contains the assertions in R.3.3 and is retained in the Context Package.

**R.3.3** The Compliance Sign-off must assert:
- That all applicable regulatory obligations identified in the Compliance Matrix have been met
- That the evidence is complete and has been reviewed
- That the Validation Report has been reviewed and there are no outstanding compliance-relevant defects
- That the Compliance Officer authorises deployment from a compliance perspective

**R.3.4** Deployment without a Compliance Sign-off is a Regulated Conformance violation. Evidence that deployment proceeded without sign-off will result in denial or revocation of certification.

**Evidence**: Signed Compliance Sign-off document.

---

## R.4 Retention Obligations

**R.4.1** All Context Packages, phase artifacts, gate documentation, deviation records, and audit logs must be retained for the period required by the most restrictive applicable regulation.

**R.4.2** Minimum retention periods by regulation:

| Regulation | Minimum Period | Notes |
|---|---|---|
| UK GDPR / GDPR | No specific requirement — follows general business records practice | But records supporting data subject rights responses must be available for the period those rights can be exercised |
| NHS / clinical records | 8 years from last treatment (adults); longer for children | Subject to NHS Records Management Code of Practice |
| CQC | 8 years from last service (general); longer for children | Subject to NHS RMCP |
| MHRA SaMD | Duration of device lifetime + 10 years | As specified in MDR 2017/745 and UKCA regulations |
| GPhC | 2 years (dispensing records) | Longer for controlled drugs: 2 years minimum |
| FCA | 5–7 years depending on product type | SYSC 9 — subject to specific product rules |
| HIPAA | 6 years from creation or last effective date | Applies to policies, procedures, documentation |

**R.4.3** In the absence of a specific regulatory retention requirement, the minimum retention period is 7 years from the date of deployment.

**R.4.4** Retention must be in a format that remains accessible and readable throughout the retention period without requiring the original software system that created the records.

**R.4.5** A retention policy must be documented. The retention policy must specify: what is retained, for how long, where it is stored, who is responsible, and how destruction is handled at the end of the retention period.

**Evidence**: Retention policy documentation. Confirmation that Context Package and artifacts are stored in a compliant retention environment.

---

## R.5 Human Oversight Protocol

**R.5.1** A Human Oversight Protocol must be documented before Phase 7 deployment.

**R.5.2** The Human Oversight Protocol must identify:
- All categories of AI output that inform decisions affecting regulated persons (patients, financial services customers, pharmaceutical dispensing decisions, regulated applicants)
- The specific human review step required before each category of AI output is acted upon
- The escalation path when an AI output is uncertain, unusual, or outside expected parameters
- The logging requirement for the human review step

**R.5.3** "Informed by AI output" is interpreted broadly: if a clinical decision is based on information the AI system surfaced or summarised, the decision is informed by AI output even if the AI did not make the decision.

**R.5.4** The Human Oversight Protocol must be reviewed and approved by the Compliance Officer.

**R.5.5** The Human Oversight Protocol must be known to and followed by all individuals whose role involves acting on AI-informed outputs. Evidence of dissemination (training records, acknowledgement) is required for certification.

**R.5.6** For EU AI Act high-risk AI systems (Annex III): the Human Oversight Protocol constitutes the organisation's Article 14 implementation. It must be designed to allow natural persons to override, disregard, or halt the AI system.

**Evidence**: Signed Human Oversight Protocol with Compliance Officer approval. Dissemination evidence (training records or acknowledgement log).

---

## Regulated Conformance — Summary Evidence Requirements

All Engineering Track Conformance evidence, plus:

| Evidence | Required |
|---|---|
| Compliance Matrix (Phase 1, with update history) | Yes |
| Compliance Officer role independence documentation | Yes |
| Compliance Officer competence documentation (MHRA SaMD if applicable) | Conditional |
| Signed Compliance Sign-off | Yes |
| Retention policy documentation | Yes |
| Human Oversight Protocol (approved by Compliance Officer) | Yes |
| Human Oversight Protocol dissemination evidence | Yes |

---

## Industry-specific guidance

### UK Healthcare (CQC + MHRA SaMD + GPhC)

Key additions to the standard Regulated Conformance requirements:
- Clinical evaluation evidence is required before Phase 7 deployment for MHRA SaMD Class IIa and above
- CQC evidence bundle must be accessible within the timeframe specified in your Success Criteria
- GPhC medication record requirements must be specified at feature level in Phase 4

Refer to [Annex B: Compliance Mapping](https://github.com/aiddlc/standard/blob/main/annexes/compliance-mapping.md) for detailed obligation mapping.

### UK Financial Services (FCA)

Key additions:
- Explainability of automated decisions must be designed into the architecture (Phase 3 ADR required)
- Senior Management Function accountability must be named in the Phase 1 Stakeholder Map
- Consumer Duty compliance must be evidenced in outcome testing (Phase 6 Validation Report)

### EU AI Act High-Risk Systems

Key additions:
- Risk classification under Annex III must be documented in the Phase 1 Compliance Matrix
- Technical documentation under Article 11 is satisfied by the accumulated Context Package if it contains all required content
- Transparency obligations (Article 13) must be specified as features in Phase 4
- Conformity assessment process must be initiated in Phase 1 and completed before deployment

---

*Regulated Conformance Criteria · AIDDLC Standard v1.0 · 10QBIT Technologies*
