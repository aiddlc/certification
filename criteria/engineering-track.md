# Engineering Track Conformance Criteria

*Normative. All "must" statements are requirements.*
*Spec reference: AIDDLC Standard v1.0, Section 9.1 — Full Conformance*

---

## Overview

Engineering Track Conformance validates that an organisation has implemented all seven AIDDLC Engineering Track phases with correct role assignment, artifact production, gate compliance, context continuity, AI attribution, deviation documentation, and audit logging.

These criteria are expanded from Section 9 of the specification with clarifications and guidance to support evidence preparation.

---

## 1. Role Assignment

**1.1** All five roles defined in Section 3 of the specification must be assigned to named individuals at project initiation:
- Intent Authority
- Domain Expert
- Technical Authority
- AI Supervisor
- Compliance Officer

**1.2** Role assignments must be documented in the Phase 1 Stakeholder Map as a required artifact.

**1.3** A single individual may hold multiple roles with the following exception: the Technical Authority and AI Supervisor must be held by different individuals (to maintain independent oversight of AI-generated content).

**1.4** Role reassignments during the project are permitted but must be documented in the Context Package with the effective date and the reason for the change.

**Evidence**: Stakeholder Map from Phase 1 Context Package.

---

## 2. Phase Execution

**2.1** All seven Engineering Track phases must be executed in the defined sequence:
1. Foundation
2. Discovery & Intelligence
3. Architecture & Design
4. Specification
5. Build
6. Validation
7. Deploy & Learn

**2.2** Phase skipping is not permitted under Engineering Track Conformance. Any departure from the phase sequence disqualifies the implementation from certification.

**2.3** Phase execution is evidenced by the production of all required artifacts for each phase, with gate documentation confirming completion.

**Evidence**: Context Package showing all seven phases with artifacts and gate documentation.

---

## 3. Artifact Production

**3.1** All required artifacts listed in Sections 5.1 through 5.7 of the specification must be produced. The required artifacts are:

**Phase 1 — Foundation**:
- Intelligence Brief
- Compliance Matrix (or documented waiver with rationale for non-regulated projects)
- Stakeholder Map
- Success Criteria
- Context Package v1

**Phase 2 — Discovery & Intelligence**:
- Domain Analysis
- Risk Register
- Domain Glossary
- Integration Map
- Context Package v2

**Phase 3 — Architecture & Design**:
- Architecture Decision Record(s)
- Data Model
- API Contracts
- Infrastructure Specification
- Context Package v3

**Phase 4 — Specification**:
- Feature Specification Set
- Acceptance Criteria
- Test Scenario Library
- Specification Completion Report
- Context Package v4

**Phase 5 — Build**:
- Source Code (version-controlled)
- Test Suite
- Build Log
- Deviation Register
- Context Package v5

**Phase 6 — Validation**:
- Validation Report
- UAT Sign-off
- Compliance Sign-off (regulated implementations)
- Performance Baseline
- Context Package v6

**Phase 7 — Deploy & Learn**:
- Deployment Runbook
- Deployment Record
- Post-Deployment Report
- Lessons Learned
- Context Package v7

**3.2** Each artifact must be attributed to a named role owner.

**3.3** Each artifact must be version-controlled.

**3.4** Artifacts must be complete at the time of gate passage. Completion of an artifact after the gate is signed off does not satisfy the requirement.

**Evidence**: Artifact inventory from Context Package, with version control references.

---

## 4. Gate Compliance

**4.1** Gate criteria must be documented as met before the next phase begins.

**4.2** Gate documentation must record:
- The date of gate passage
- The name and role of the approving individual
- The status of each gate criterion (met / not applicable with rationale / deferred with rationale and risk acceptance)

**4.3** Post-hoc gate approval is not permitted. An implementation that has begun a phase before its gate documentation is complete does not meet this criterion, regardless of whether the gate criteria were substantively satisfied at the time.

**4.4** A gate criterion may be documented as "not applicable" only with a specific, written rationale. "Not applicable" requires explicit justification, not assumption.

**Evidence**: Gate documentation for all seven phases, extracted from or referenced in Context Packages.

---

## 5. Context Package Integrity

**5.1** A Context Package must be created at the end of Phase 1 and updated at each subsequent phase boundary (Phases 2 through 7).

**5.2** Context Packages must be version-controlled. Each version must be stamped with the phase boundary at which it was created or updated (e.g., CP-v1.0, CP-v2.0, through CP-v7.0).

**5.3** The Context Package is the primary mechanism by which the principle "Context Never Dies" is implemented. It is not a summary — it accumulates all project knowledge.

**5.4** A loading protocol must be documented. The protocol must specify: the procedure for loading the current Context Package at the start of an AI generation session, and the steps taken if the Context Package is unavailable.

**5.5** AI generation sessions must not begin without the current Context Package being explicitly loaded. Evidence of loading protocol adherence is required (e.g., session logs, AI session configuration records).

**Evidence**: Context Package v7 (containing all prior versions), loading protocol documentation, session records.

---

## 6. AI Attribution

**6.1** All AI-generated content in artifacts must be identified as AI-generated. The attribution method must be consistent across all artifacts.

Acceptable attribution methods include:
- Inline annotation: `[AI-generated, reviewed and approved by [Role], [Date]]`
- Section header notation: `## [Section name] (AI-generated draft, approved [Date])`
- Artifact-level attribution statement in the artifact header

**6.2** AI generation sessions must be logged. The session log must record:
- Date and time
- The model or AI system used
- A summary or reference to the prompt(s) used
- The outcome: accepted / modified / rejected
- The name of the AI Supervisor who supervised the session

**6.3** The session log must be retained for the duration of the audit log retention period.

**Evidence**: AI attribution examples from at least three different artifacts. Session log sample.

---

## 7. Deviation Documentation

**7.1** All deviations from approved specifications must be documented in the Deviation Register.

**7.2** The Deviation Register must be created in Phase 5 (Build) and may be pre-populated with deviations identified in earlier phases.

**7.3** Each deviation record must include:
- The specification section or artifact requirement departed from
- The nature of the departure (what was specified vs. what was implemented)
- The rationale for the deviation
- The approval of the Technical Authority (name and date)
- The impact assessment (what risk or quality change results from this deviation)

**7.4** Silent deviations — departures from specification without documentation and approval — are conformance violations that disqualify the implementation from certification.

**7.5** A zero-deviation declaration is acceptable if the implementation genuinely has no deviations. The declaration must be signed by the Technical Authority.

**Evidence**: Deviation Register (or zero-deviation declaration signed by Technical Authority).

---

## 8. Audit Log

**8.1** An audit log of all AI generation actions must be maintained throughout the implementation.

**8.2** The audit log must contain, for each AI generation action:
- Date and time
- The AI system or model used
- The phase in which the generation occurred
- The artifact the generation contributed to
- The AI Supervisor present
- The disposition (accepted / modified / rejected)

**8.3** The audit log must be retained for a minimum of 24 months from the date of deployment.

**8.4** The audit log must be in a format that remains readable without proprietary tooling.

**Evidence**: Audit log sample covering a representative 30-day period during the Phase 5 build.

---

## Summary Evidence Requirements

| Evidence | Required for Certification |
|---|---|
| Completed self-assessment checklist | Yes |
| Context Package v7 (complete cycle) | Yes |
| Gate documentation — all seven phases | Yes |
| Deviation Register (or zero-deviation declaration) | Yes |
| Audit log sample (30-day period, Phase 5) | Yes |
| AI attribution examples (minimum 3 artifacts) | Yes |
| Loading protocol documentation | Yes |

---

*Engineering Track Conformance Criteria · AIDDLC Standard v1.0 · 10QBIT Technologies*
