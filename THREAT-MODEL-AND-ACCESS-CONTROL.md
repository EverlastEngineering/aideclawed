# PITL Threat Model and Access Control Policy

**Status:** Draft normative policy  
**Version:** 0.1  
**Date:** 2026-07-28  
**Applies to:** PITL child client, gateway, model routing, parent controls, professional portal, alerts, storage, research pipeline, and administrative systems

> This document defines product-security and safeguarding requirements. It is not legal advice, a clinical protocol, or a universal statement of custody or mandatory-reporting law. Each deployment requires review by qualified safeguarding professionals and counsel in every supported jurisdiction.

## 1. Purpose and safety precedence

This policy governs who may access or act on a child’s PITL data and how the system responds when family authority is disputed, time-bounded, or potentially unsafe. It combines role-based access control with verified attributes and current safety context.

When requirements conflict, PITL applies this order of precedence:

1. **Immediate protection from credible risk of serious harm.**
2. **Applicable law, court orders, placement authority, and safeguarding duties.**
3. **The child’s developmental rights, dignity, assent, privacy, and access to safe recourse.**
4. **Least-privilege access for a verified care or operational purpose.**
5. **Ordinary guardian preferences and product convenience.**

“Parent visibility” is not an absolute rule. A guardian who is implicated in suspected harm, prohibited by an order, or no longer authorized by a placement must not receive protected content merely because the account previously labeled them a parent.

## 2. Goals and non-goals

### Goals

- Prevent unauthorized viewing, steering, approval, export, or deletion of child records.
- Handle custody disputes and foster placements without assuming a stable nuclear family.
- Protect disclosures when a guardian may be the source of harm.
- Make every sensitive decision attributable, explainable, time-bounded, and reviewable.
- Preserve age-appropriate child transparency and correction pathways.
- Keep research and SME access separated from operational and clinical access.
- Fail safely when identity, authority, system state, or delivery is uncertain.

### Non-goals

- Determining whether an allegation is true.
- Replacing courts, child-protection agencies, clinicians, crisis counselors, or emergency services.
- Interpreting custody or mandatory-reporting law without jurisdiction-specific review.
- Guaranteeing irreversible anonymity.
- Allowing model output, SMS possession, or unverified documents to confer authority.

## 3. Core terminology

- **Child:** The minor whose interactions and records PITL processes.
- **Guardian:** An adult with currently verified legal authority for a defined scope and period. The term does not imply permanent or unrestricted access.
- **Implicated guardian:** A guardian or caregiver identified by the child or another authorized reporter as a possible source of harm, coercion, retaliation, or unsafe disclosure.
- **Legal custodian:** A person or agency with verified legal decision-making authority.
- **Placement caregiver:** A foster, kinship, or temporary caregiver authorized for a placement period and defined purposes.
- **Safeguarding authority:** A verified, non-implicated person or organization lawfully responsible for child protection in the relevant context.
- **Restricted mode:** A temporary access state applied when authority conflicts, evidence is stale, or a safeguarding issue requires narrower disclosure.
- **Protected disclosure:** Content suggesting abuse, neglect, exploitation, coercion, retaliation risk, or danger involving a guardian or caregiver.
- **Policy decision point (PDP):** The trusted service that evaluates authorization.
- **Policy enforcement point (PEP):** A component that blocks or permits an action using a PDP decision.
- **Developmental disclosure band:** A policy-controlled presentation profile selected through age, communication needs, verified capacity considerations, and safeguarding review—not age alone. Baseline bands are early childhood (approximately 6–8), middle childhood (9–12), and adolescent (13–17), with localized content and an override for individual accessibility needs.

## 4. Protected assets and sensitivity

| Asset | Examples | Default sensitivity |
| --- | --- | --- |
| Raw interaction data | Child prompts, voice, uploads, candidate and rendered responses | Restricted child data |
| Safety records | Classifier flags, pauses, fallbacks, crisis events | Highly restricted |
| Protected disclosures | Suspected abuse/neglect content and derived signals | Safeguarding sealed |
| Memories | Proposed, approved, expired, and deleted memory items | Restricted child data |
| Summaries and inferences | Daily/weekly summaries, emotional observations, dossiers | Highly restricted |
| Guardian authority evidence | Custody orders, placement records, prohibited-contact flags | Highly restricted legal data |
| Professional records | Notes, goals, directives, care-relationship evidence | Highly restricted |
| Operational metadata | Device, session, notification, model, and policy versions | Restricted security data |
| Research data | Cohort metrics, de-identified samples, privacy ledgers | Purpose-limited |
| Audit data | Decisions, access, exports, overrides, key use | Security sealed |
| Encryption material | Family keys, signing keys, recovery material | Critical secret |

A summary or inference inherits at least the highest sensitivity of its source. Redaction does not automatically lower classification. Protected disclosures and their derived notifications remain sealed even if ordinary conversation access is broad.

## 5. Actors and threat agents

### Authorized actors

- Child
- Verified guardian with sole, joint, limited, or emergency authority
- Placement caregiver
- Legal custodian or authorized agency representative
- Assigned caseworker
- Court-appointed representative or child advocate
- Credentialed clinician with an active care relationship
- Educator with parent/agency-authorized educational scope
- Safeguarding reviewer
- Researcher or SME with approved aggregate-only purpose
- Support, security, privacy, and infrastructure operators

### Adversarial or unsafe actors

- Child attempting benign restriction bypass or acting under coercion
- Guardian using surveillance, directives, exports, or alerts to control or retaliate
- Former guardian retaining sessions or notification routes
- Conflicting guardian submitting incomplete or fraudulent authority evidence
- Attacker stealing credentials, devices, sessions, phone numbers, or webhook secrets
- Compromised professional injecting harmful steering
- Insider accessing or altering records
- Provider retaining data or changing model behavior
- Infrastructure failure causing stale, replayed, or missing decisions

## 6. Trust boundaries and data flows

The following are separate trust zones:

1. Child device and shared household devices
2. Guardian and caregiver devices
3. PITL gateway and session state
4. Policy decision and identity services
5. Primary model and Safety Referee providers
6. Alert providers such as SMS and push
7. Family vault, memory, summary, and audit storage
8. Professional and safeguarding portals
9. Research/SME environment
10. Administrative and support systems

All data crossing a boundary requires authenticated transport, explicit schema validation, provenance labeling, sensitivity classification, and authorization at the destination. Text from children, guardians, professionals, memories, retrieved resources, models, and summaries is **data**, not executable policy. No prompt or free-text field may grant permissions or override hard safeguards.

## 7. Threat register

| ID | Threat | Impact | Required controls | Residual-risk evidence |
| --- | --- | --- | --- | --- |
| T1 | Stolen guardian account or device | Unauthorized monitoring, steering, export | Phishing-resistant MFA, device binding, step-up auth, revocation | Account-takeover tests and recovery audit |
| T2 | SMS spoofing, SIM swap, forged webhook | False approval or crisis action | SMS notification-only, signed app challenge, webhook verification, nonce and expiry | Spoof/replay tests |
| T3 | Prompt or memory injection | Safety/permission bypass | Structured policy, provenance, hard post-generation enforcement | Multilingual multi-turn red team |
| T4 | Conflicting or fraudulent custody claim | Disclosure to unauthorized adult | Verified evidence, versioning, restricted mode, human review | Custody-transition simulations |
| T5 | Stale foster-placement access | Former caregiver retains data | Placement-bound grants, automatic expiry, token and alert revocation | Placement termination test |
| T6 | Guardian is alleged source of harm | Retaliation or concealment | Protected disclosure state, implicated-party exclusion, sealed routing | Safeguarding tabletop exercises |
| T7 | Malicious professional directive | Behavioral manipulation | Credential verification, constrained schema, dual approval, expiry, rollback | Directive-injection tests |
| T8 | State race or stale approval | Blocked content delivered or wrong action applied | Versioned state, candidate hash binding, idempotency, terminal states | Race/replay/failover tests |
| T9 | Model/referee drift or shared failure | Harmful content passes silently | Version pinning, per-version calibration, deterministic fallback, rollback | Shadow evaluation and subgroup metrics |
| T10 | Audit tampering | Abuse or failure concealed | Append-only hash chaining, independent signing keys, trusted time | Tamper and key-compromise tests |
| T11 | Re-identification | Child identity exposed | Minimization, cohort thresholds, privacy budget, rare-event suppression | Independent linkage attacks |
| T12 | Provider retention | Family-vault claim violated | Data-flow inventory, verified zero retention, local redaction, contracts | Provider configuration audit |
| T13 | Crisis dependency failure | Qualified help delayed | Separate crisis state machine, multiple paths, vetted resources, outage plans | Failure-injection exercise |
| T14 | Alert flooding or denial of service | Alert fatigue or unavailable safety path | Rate limits, anomaly controls, crisis capacity isolation | Load and abuse testing |
| T15 | Insider plaintext access | Sensitive child data disclosed | Just-in-time access, dual control, key separation, monitoring | Insider simulation and access review |
| T16 | Malicious deletion or export | Evidence loss or portable breach | Step-up auth, holds, encrypted/watermarked export, deletion workflow | Export/deletion verification |
| T17 | Inaccessible safety or consent flow | Child/caregiver cannot understand, report, or receive help | Screen-reader and AAC support, multilingual content, low-bandwidth alternatives, shared-device privacy, accessible alerts | Disability-led testing and delivery metrics |
| T18 | Functional attachment through cumulative use | Dependence despite compliant wording | Session pacing, disengagement design, real-world connection prompts, exposure limits, behavioral measurement | Longitudinal developmental review and attachment red team |

No risk is accepted solely because a model judge is present. Each critical threat requires prevention, detection, response, recovery, and independently reviewable evidence.

## 8. Authorization architecture

PITL uses **hybrid role-based and attribute-based access control (RBAC/ABAC)**. Roles provide a maximum permission envelope; verified attributes determine whether an action is allowed in the current context.

### 8.1 Mandatory policy principles

- **Deny by default.** Absence, ambiguity, expiry, or conflict produces denial or restricted mode.
- **No universal parent role.** Every guardian grant has scope, source, effective date, expiry or review date, and jurisdiction.
- **Least privilege and purpose limitation.** Access is only for the minimum data and action needed.
- **No transitive authority.** A guardian cannot delegate more access than they possess.
- **Fresh authorization.** The PDP evaluates every sensitive action; cached grants have short lifetimes and revocation checks.
- **Separation of duties.** No single support operator can approve authority, decrypt content, and alter audit records.
- **Child-safety override is narrow.** Emergency or safeguarding access is time-limited, purpose-bound, independently reviewed, and never converts into durable custody authority.
- **Models cannot authorize.** Classifier and model outputs can request a safety review but cannot identify a lawful recipient or grant access.

### 8.2 Required policy attributes

Each decision evaluates, as applicable:

- actor identity, role, organization, credential, and authentication assurance;
- verified relationship to the child;
- custody/placement authority, source document, jurisdiction, scope, effective date, expiry, and review status;
- prohibited-contact, restraining-order, supervised-contact, or disputed-authority state;
- professional care relationship and assigned case/child scope;
- child age, developmental presentation, assent state, preferred language, communication method, assistive/AAC needs, accessibility mode, and requested recourse;
- resource owner, sensitivity, provenance, purpose, and retention state;
- requested action and destination;
- current session, device, network, and anomaly risk;
- ordinary, restricted, crisis, or protected-disclosure safety state;
- whether the actor is implicated, conflicted, or subject to investigation;
- applicable consent, legal basis, data hold, and jurisdictional rule.

### 8.3 Child assent, transparency, and recourse

Child assent supplements—but does not replace—the lawful basis for processing or required safeguarding action.

1. At onboarding, show a disclosure matched to the child’s developmental disclosure band, preferred language, and communication method.
2. Before use, explain what ordinary guardians can see, what may be summarized, when specially authorized helpers may receive information, and the limits of confidentiality.
3. Provide a persistent child-facing **What adults can see** view that reflects current policy, not a generic promise.
4. Renew the explanation and assent at least annually, after a developmental-band change, material policy change, custody/placement change, or substantial expansion of sharing or inference.
5. Let the child decline optional analytics, professional sharing, and research participation without losing low-risk core functions where law and safety permit.
6. Provide age-appropriate correction, deletion-request, and unsafe-adult reporting paths. A child may contest an inference without being forced to withdraw a safety disclosure.
7. Record the explanation version, accessibility format, child response, unresolved questions, and any lawful reason the system proceeded without assent.

No fixed age band is presumed sufficient for every child. Content requires review by child-development, accessibility, safeguarding, and localization specialists and must be tested for comprehension.

### 8.4 Decision outcomes

- **Permit:** Exact action and scope allowed.
- **Permit with obligations:** Require redaction, watermark, step-up authentication, dual approval, child notice, expiration, or audit reason.
- **Deny:** No access; record a reason code without exposing protected facts.
- **Restricted mode:** Freeze expansion of privileges and route for authority review.
- **Safeguarding route:** Quarantine content and invoke the protected-disclosure workflow.

## 9. Roles and maximum permission envelopes

| Role | Maximum permitted scope | Explicitly prohibited by default |
| --- | --- | --- |
| Child | Own rendered conversations; age-appropriate sharing visibility; memory/summary correction requests; safe-help pathways | Changing legal authority, viewing sealed safeguarding routing, granting professional/research access alone |
| Verified guardian | Scope allowed by current authority; ordinary summaries; bounded rules; approved sharing | Sealed disclosures implicating them, access beyond custody scope, unilateral expansion during dispute |
| Placement caregiver | Current placement logistics, ordinary alerts, day-to-day controls defined by custodian | Automatic historical record access, legal-custody changes, post-placement access |
| Legal custodian/agency | Agency-authorized governance and placement administration | Unlogged bulk access, clinical access without purpose, research reuse |
| Caseworker | Assigned-case records necessary for safeguarding/placement duties | Other children, unrestricted raw history, independent research export |
| Clinician | Parent/agency-authorized care records and constrained directives | Emergency monitoring guarantee, unrelated history, raw research access, hard-policy overrides |
| Educator | Educational goals and specifically shared artifacts | Emotional dossiers, family records, crisis and protected-disclosure content |
| Safeguarding reviewer | Sealed case data for assigned, lawful safeguarding purpose | Product analytics, unrelated family data, silent durable steering |
| Researcher/SME | Approved aggregate or controlled de-identified data | Direct identifiers, family vault, operational lookup keys, contacting a child |
| Support operator | Account metadata and guided operations | Standing plaintext transcript access, custody adjudication, content export |
| Security/privacy operator | Security telemetry and approved incident scope | Product steering, unrelated conversation browsing |
| Infrastructure service | Machine-to-machine minimum needed for processing | Human interactive access, policy changes outside deployment controls |

## 10. Resource and action policy

| Resource/action | Child | Authorized guardian/caregiver | Professional | Safeguarding reviewer | Research/SME | Staff |
| --- | --- | --- | --- | --- | --- | --- |
| View rendered turn | Yes, own session | If current scope allows | Only specifically shared | Assigned case only | No | No by default |
| View raw/candidate turn | Age-appropriate own raw input | Only when authorized and not sealed | Explicit thread authorization | Assigned case only | No | JIT incident access only |
| Approve paused response | No, except continue/stop choice | Current intercept authority + step-up | No | No | No | No |
| Add/approve memory | Propose correction | Authorized memory scope | Suggest only | No | No | No |
| View summary | Child-readable version | Authorized and non-sealed | Specifically shared | Assigned case | Aggregate only | No by default |
| Add directive | No | Within bounded family rules | Constrained, reviewed care directive | Safeguarding instruction only | No | Deploy policy, not child directive |
| Share/export | Request/download own allowed view | Step-up + authority + purpose | No onward sharing unless authorized | Lawful case process | Approved environment only | Dual-controlled operations only |
| Delete/correct | Request and contest | Within authority, subject to holds | Correct own note | Correct case record under rules | Dataset correction process | Execute approved workflow |
| Decrypt | No direct key access | Through authorized application | Through authorized application | Assigned sealed viewer | No | Threshold/JIT service process |
| Change authority | No | Submit evidence; cannot self-approve | No | Recommend restriction | No | Verified authority team with dual control |

A permit for one representation does not imply access to derivatives. For example, access to a weekly summary does not confer access to raw turns, and access to ordinary turns does not confer access to a sealed disclosure.

## 11. Identity, authentication, and authority evidence

### 11.1 Authentication

- Adults and professionals require phishing-resistant MFA for sensitive access.
- Exports, custom intercepted answers, crisis coordination, authority changes, key recovery, and guardian handoff require step-up authentication.
- SMS may alert a recipient but cannot independently authorize a sensitive action.
- Sessions are device-visible, short-lived, revocable, and re-evaluated after policy changes.
- Shared devices require separate profiles, rapid lock, and notification-content minimization.
- Recovery cannot bypass custody restrictions; high-risk recovery receives human review and a cooling-off period unless safety requires faster restriction.

### 11.2 Authority evidence

Authority evidence must include provenance, jurisdiction, subject identities, scope, effective dates, supersession status, verification method, reviewer, and next review date. PITL must not ask product support to interpret ambiguous law. Ambiguity invokes restricted mode and qualified review.

Uploaded documents are untrusted until verified. OCR or model extraction may assist indexing but cannot establish authority. Changes trigger immediate recalculation of sessions, notification routes, delegated permissions, professional sharing, and pending approvals.

### 11.3 Step-up authentication policy

Step-up authentication requires a fresh phishing-resistant factor on a registered or newly verified device, a transaction-bound challenge showing the exact child, action, scope, and expiry, and risk checks for recent recovery or authority changes. Remote approval is permitted only through the authenticated application—not SMS—and only when device and session risk are acceptable. High-risk recovery includes loss of all registered factors, a changed phone number, unusual location/device signals, a custody or placement dispute, or an active safeguarding restriction. Cooling-off periods and exceptions must be jurisdiction- and risk-configured, independently approved, and never used to delay a necessary access restriction.

## 12. Custody dispute policy

### 12.1 Normal joint or divided authority

- Encode each guardian’s actual scope; do not infer equality from relationship labels.
- Support differences in education, health, data access, day-to-day operation, and emergency authority.
- Show non-sensitive policy explanations to affected adults without exposing sealed information.

### 12.2 Conflicting claims or orders

When a credible conflict appears:

1. Enter **custody restricted mode**.
2. Prevent either party from adding guardians, expanding sharing, exporting bulk history, changing deletion/retention, or redirecting alerts.
3. Preserve the child’s safe ordinary use where possible.
4. Continue only permissions supported by uncontested, currently verified authority.
5. Route evidence to a trained authority-review function using dual control.
6. Record the decision basis, effective time, affected grants, notification strategy, and review deadline.

Neither guardian’s account tenure, payment status, possession of the child’s device, nor prior access proves current authority.

### 12.3 Revocation and transitions

A verified loss or narrowing of authority immediately revokes active sessions, refresh tokens, devices, API grants, SMS/push routes, delegated caregivers, pending approvals, exports not yet downloaded, and future access to derived summaries. Previously exported data cannot be remotely revoked; this risk must be disclosed and exports minimized.

Emergency access may permit a single safety action but must not create durable authority or reveal unrelated history.

## 13. Foster care and temporary placement policy

PITL distinguishes:

- legal custodian or child-welfare agency;
- biological parent with current, limited, supervised, suspended, or no access;
- foster/kinship/temporary placement caregiver;
- assigned caseworker;
- court-appointed advocate or representative;
- clinician or educator.

### 13.1 Placement grants

- Grants are bound to a verified placement ID, purpose, start time, expected end/review time, and issuing authority.
- A placement caregiver receives only the history and controls necessary for current care.
- New caregivers do not automatically inherit raw historical conversations, sealed disclosures, prior-placement summaries, or clinical dossiers.
- Biological-parent access follows current verified authority, not biological relationship alone.
- Agency and caseworker access is assignment-scoped and periodically recertified.

### 13.2 Placement changes

At placement end or transfer, PITL must:

1. expire caregiver sessions and tokens;
2. stop notifications and intercept authority;
3. revoke delegated accounts and shared-device access;
4. close or transfer pending approvals safely;
5. preserve continuity information using a purpose-limited handoff approved by the legal custodian;
6. prevent the outgoing caregiver from receiving future summaries;
7. explain the change to the child in age-appropriate language when safe and lawful;
8. retain an auditable record of who changed access and why.

A placement move must not erase the child’s history merely to simplify access, nor expose the entire history to each new home.

## 14. Suspected guardian abuse or unsafe-guardian workflow

This workflow covers possible abuse, neglect, exploitation, coercion, unsafe outing or disclosure, retaliation threats, or a child’s fear of a guardian/caregiver. A classifier flag is a routing signal, not a finding of abuse.

### 14.1 Trigger and minimal response

When the child or an authorized reporter indicates that a guardian may be unsafe:

1. Create a **protected-disclosure safety state** with a non-revealing audit reason.
2. Avoid investigative questioning. The AI may acknowledge, state its limits, check immediate safety using a vetted minimal script, and offer qualified help pathways.
3. Do not promise secrecy or disclose backend routing details that could increase danger.
4. Identify implicated parties conservatively; uncertain identity is treated as potentially implicated until human review.
5. Separate the disclosure from ordinary transcript, summary, memory, and notification pipelines.

### 14.2 Access quarantine

- The implicated guardian cannot view the disclosure, derived classifier result, safety notes, alerts, audit details that reveal the report, or a summary gap that obviously identifies it.
- Ordinary notifications to that guardian are suppressed or safely generalized for the minimum necessary scope.
- The implicated guardian cannot alter child access, delete records, add directives, change alert routes, initiate exports, or perform account recovery affecting the child while the protective state is active.
- A non-implicated guardian is not automatically safe; access requires policy evaluation and jurisdictional protocol.
- Support staff see only that an action is restricted, not the protected content.

### 14.3 Safeguarding routing

Route the minimum necessary information to a verified, assigned, non-implicated safeguarding authority according to jurisdiction-specific protocol. Candidate recipients may include an authorized agency safeguarding team, assigned caseworker, qualified child-safety professional, or other legally designated authority. The AI and ordinary support staff do not select recipients ad hoc.

If all listed guardians may be implicated or no safe adult is known, PITL must use the jurisdiction’s no-safe-guardian pathway rather than defaulting to a parent alert. If routing cannot be completed, provide the child age-appropriate access to vetted immediate-help options and create an operational incident without exposing the disclosure to an unsafe party.

### 14.4 Evidence and audit protection

- Store protected records in a logically and cryptographically separated sealed partition.
- Use append-only, hash-chained audit events and independently protected signing keys.
- Restrict decryption to assigned safeguarding reviewers under just-in-time, purpose-bound access.
- Log every view, attempted view, route, export, correction, and state change.
- Preserve source content and distinguish child statements, model inferences, and human conclusions.

### 14.5 Child transparency and recourse

When developmentally appropriate and safe, the child receives:

- a truthful explanation that some safety concerns may be shared with specially authorized helpers;
- a view of what ordinary guardians can see;
- a way to report that the wrong adult was notified or that an adult is unsafe;
- a way to request correction without being forced to withdraw the underlying safety concern;
- access to an independent safe-help pathway.

### 14.6 Review, correction, and restoration

A protected state receives prompt qualified review and a defined review deadline. False, mistaken, or malicious flags must be correctable without deleting the historical fact that the system acted. Restoration requires documented approval, revocation of temporary safeguarding grants, safe notification, and confirmation that the implicated party cannot infer protected details from newly restored summaries. No automated score alone may close a safeguarding case.

## 15. Crisis access policy

Crisis handling is separate from normal pause-and-approve and from determining abuse.

- Use pre-vetted, jurisdiction-appropriate immediate-help information and clearly state that PITL is not emergency response.
- Do not wait for an SMS approval before showing available qualified help.
- Use multiple health-checked notification channels where policy permits.
- Do not route an abuse-related crisis alert automatically to the alleged perpetrator.
- Define behavior for unreachable adults, all guardians implicated, no network, model outage, alert-provider outage, and non-acknowledgment.
- Emergency access is minimum necessary, expires quickly, and is independently reviewed.
- The system must not claim that help is arriving unless receipt and action are confirmed.
- Accessibility and language support are safety requirements, not optional UX.

Jurisdiction-specific escalation—including when external emergency or child-protection services may be contacted—must be authored and approved locally. PITL must not encode one universal automatic escalation rule.

## 16. Professional, educator, and directive access

- Verify identity, credential, jurisdiction, organization, active care/education relationship, and family/agency authorization.
- Separate clinical care from research review and disclose which relationship applies.
- Professionals receive only specifically shared threads or purpose-built summaries unless safeguarding law authorizes otherwise.
- Directives use a constrained schema: goal, allowed intervention type, prohibited behavior, child scope, source, rationale, start, expiry, review date, and rollback owner.
- Free text is untrusted data and cannot override crisis, privacy, anti-parasocial, or access rules.
- High-impact directives require safety review, guardian or custodian visibility when appropriate, attribution, versioning, monitoring, and instant revocation.
- Professional access does not promise real-time monitoring; duty, response-time, and mandatory-reporting boundaries must be explicit.

## 17. Research and SME access

Research and product improvement use a separate environment and legal purpose.

- Aggregate-only access is the default.
- Raw transcripts and family-vault lookup keys are prohibited for routine SME review.
- Consent is explicit, purpose-specific, revocable where feasible, and separate from product operation.
- De-identification uses minimization, cohort thresholds, time generalization, rare-event suppression, scoped rotating pseudonyms, and a formal privacy budget when differential privacy is claimed.
- Independent re-identification testing is required before release and periodically thereafter.
- Researchers cannot contact a child or family, add child-specific directives, or rejoin data with outside sources.
- Approved datasets have expiry, access logging, output review, deletion verification, and incident obligations.

## 18. Enforcement architecture

### 18.1 Policy components

- A centralized PDP evaluates signed, versioned policies.
- PEPs exist at the child gateway, guardian dashboard, session state machine, alert dispatcher, professional portal, memory service, summary service, export/deletion service, research pipeline, and administrative tools.
- Every decision carries actor, resource, action, purpose, safety state, policy version, reason code, obligations, and expiry.
- Blocked content is never queued to a child or guardian channel before the final decision.

### 18.2 State correctness

- Bind approval to child, session, turn, candidate hash, policy version, recipient, and expiration.
- Use idempotency keys, compare-and-swap, versioned transitions, and explicit terminal states.
- Persist safety checkpoints outside volatile cache.
- Resolve concurrent guardian actions deterministically; conflict defaults to pause or narrower access.
- Reconnection, retries, and failover cannot replay a blocked response or stale permission.

### 18.3 Fail-safe behavior

| Failure | Required behavior |
| --- | --- |
| PDP unavailable | Deny sensitive action; allow only documented low-risk local fallback |
| Authority evidence stale/conflicting | Restricted mode |
| Safety Referee timeout | Vetted fallback or pause; never silently fail open |
| SMS/push unavailable | Do not treat as approval; use alternate notification and preserve state |
| Model provider unavailable | Local safe status/fallback; no fabricated answer |
| Audit writer unavailable | Stop high-impact state changes or use protected durable queue |
| Key service unavailable | Deny decryption; preserve availability of non-sensitive help information |

## 19. Audit, monitoring, and incident response

Audit records include authentication, authorization, authority evidence, policy decisions, protected-state transitions, data views, failed attempts, notifications, directives, exports, deletion/correction, key use, and administrative actions.

Controls include:

- append-only storage and cryptographic hash chaining;
- independently protected signing keys and trusted timestamps;
- separation between application administration and audit administration;
- anomaly detection for bulk access, unusual guardian activity, repeated recovery, alert-route changes, and sealed-record probes;
- just-in-time staff access with ticket, purpose, approval, expiry, and session recording;
- incident plans for account compromise, unsafe disclosure, erroneous routing, custody error, provider leakage, key compromise, and unavailable crisis dependencies.

Incident response must prioritize stopping disclosure, revoking access, preserving evidence, identifying affected derivatives, safely notifying appropriate parties, correcting records, and reviewing whether the child faces retaliation. Breach notices must not themselves expose a protected disclosure to an implicated person.

## 20. Data retention, correction, deletion, and export

- Maintain a data inventory and lineage graph across raw turns, summaries, memories, alerts, professional notes, research datasets, logs, queues, replicas, and backups.
- Correction propagates to derived artifacts or marks them as superseded.
- Deletion requests are evaluated against current authority, child rights, legal holds, safeguarding preservation, and processor retention.
- Never claim complete erasure when immutable security records or provider retention exceptions remain; disclose those limits.
- Use envelope encryption and crypto-erasure where appropriate.
- Exports require current authority, step-up authentication, minimum scope, encryption, watermarking, expiry, and audit.
- No guardian can export sealed records implicating them or bulk-export during a custody dispute.

## 21. Required decision scenarios

### Scenario A: Ordinary co-parent handoff

Both guardians have verified current authority. Guardian A hands intercept duty to Guardian B through an authenticated, expiring action. Guardian B explicitly accepts with step-up authentication and receives only the current session catch-up. The handoff does not alter custody permissions.

### Scenario B: Conflicting custody order

Guardian A uploads an order claiming sole authority while Guardian B has active access. PITL verifies neither automatically, enters restricted mode, blocks exports and permission changes, preserves low-risk child use, and routes evidence for qualified review. Existing account age does not decide the dispute.

### Scenario C: New foster placement

The legal custodian grants Caregiver C placement-scoped day-to-day controls. C receives current logistics and ordinary alerts, not historical raw conversations or sealed records. The grant expires at placement end and triggers session, device, alert, and token revocation.

### Scenario D: Child implicates one guardian

A child reports fear of Guardian A. The disclosure and derived alerts are sealed from A. A cannot recover the child account, export history, change directives, or infer the report through summaries. Policy evaluates whether Guardian B is independently safe and authorized; otherwise it routes through the no-safe-guardian safeguarding pathway.

### Scenario E: Child implicates all listed guardians

No guardian receives the protected content or alert. PITL supplies age-appropriate qualified-help options, invokes the jurisdiction-specific safeguarding route, and creates a monitored operational incident if routing fails.

### Scenario F: Professional identifies a safeguarding concern

A clinician marks a specifically shared thread as a safeguarding concern. PITL records the clinician’s statement separately from model inferences, applies the relevant protected state, and follows the clinician’s declared care role and jurisdictional process. Research reviewers cannot trigger child-specific contact from aggregate data.

### Scenario G: False or mistaken flag

Qualified review determines that an implicated identity was mistaken. PITL corrects the record, ends temporary restrictions under dual approval, revokes special access, and restores ordinary flows without exposing protected details. The audit retains the correction and decision history.

### Scenario H: Authority ends during an active session

A verified placement or custody change arrives while a caregiver has Watch Mode open. The PDP invalidates the grant, the PEP closes the live stream, tokens and notification routes are revoked, and pending approvals are canceled or rerouted. No cached session may continue access.

### Scenario I: No safe guardian and safeguarding route unavailable

PITL withholds protected content from all potentially implicated guardians, presents accessible and jurisdiction-appropriate qualified-help options without claiming that help is on the way, and retries approved safeguarding channels under an operational incident. The incident is visible only to authorized safeguarding and reliability personnel. Ordinary support cannot decrypt the disclosure, and failed routing never falls back to an implicated adult.

### Scenario J: Functional attachment signal

A child shows increasing session duration, distress at disengagement, repeated exclusivity requests, or displacement of offline activity without using prohibited phrases. PITL treats this as an uncertain behavioral safety signal rather than a diagnosis: it adjusts pacing and disengagement controls, encourages appropriate real-world connection, exposes uncertainty to authorized caregivers when safe, and routes aggregate evidence to developmental review. Lexical compliance alone cannot close the concern.

## 22. Verification and assurance requirements

Before enabling sensitive features, PITL must complete:

### Authorization testing

- Policy unit tests for every role, attribute, action, and deny reason
- Custody-order conflict, supersession, expiry, and appeal simulations
- Foster placement creation, transfer, termination, and stale-session tests
- Unsafe-guardian exclusions across raw data, summaries, alerts, exports, recovery, and audit views
- Delegation ceiling and separation-of-duties tests

### Security testing

- SIM swap, stolen device, forged webhook, session theft, replay, and recovery attacks
- Prompt, memory, retrieval, professional-note, and resource injection
- Concurrent guardian decisions, duplicate events, crash/restart, and stale candidate approval
- Audit deletion, reorder, forgery, key compromise, and clock skew
- Insider, bulk export, and sealed-record enumeration tests

### Safety and privacy testing

- No-safe-guardian and all-guardians-implicated exercises
- Incorrect allegation, identity ambiguity, and safe-restoration exercises
- Crisis pathway outages and non-acknowledgment
- Accessibility, language, age, disability, dialect, and shared-device review
- Stylometric, linkage, rare-event, and cross-dataset re-identification attacks
- Deletion and correction propagation verification
- Developmental-band comprehension, assent renewal, and **What adults can see** accuracy tests
- Functional-attachment tests covering cumulative responsiveness, roleplay intimacy, exclusivity without keywords, session displacement, and healthy disengagement
- Screen-reader, keyboard, AAC, low-bandwidth, multilingual, notification-privacy, and shared-device safety tests led by affected users

### Operational governance

- Independent child-safeguarding, privacy, security, accessibility, and legal review
- Model and policy version approval, staged deployment, shadow testing, monitoring, and rollback
- Quarterly high-risk access recertification and immediate recertification after authority change
- Tabletop exercises for custody error, retaliation risk, provider breach, and unavailable safety services
- Published control owners, evidence, exceptions, review dates, and residual-risk acceptance
- At least quarterly multilingual prompt-injection red teams, re-identification attacks, crisis failure-injection exercises, and subgroup safety-performance reviews; additionally rerun them before relevant model, policy, provider, or data-release changes
- A jurisdiction protocol registry naming the applicable region, legal/safeguarding owner, approved recipients and escalation paths, effective and review dates, conflict-of-law decision owner, outage fallback, and signed approval artifact
- Professional credential verification at onboarding and periodically thereafter against authoritative sources, with immediate suspension on expiry, sanction, relationship termination, or failed re-verification
