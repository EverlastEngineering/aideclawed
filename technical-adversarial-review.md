# Technical Adversarial, Security, Privacy, and Reliability Review

**Review date:** 2026-07-28  
**Scope:** Consolidated PITL vision in `README.md`

## Executive concerns

The architecture mediates sensitive child conversations across models, policy engines, SMS, dashboards, storage, and professional portals. Its most serious risks are unauthorized approvals, safety bypasses, silent component failure, data re-identification, compromised professional steering, tampered audit records, and crisis workflows that fail when a guardian or provider is unavailable.

## Threat model

| Actor or condition | Capability or failure |
| --- | --- |
| Curious/adversarial child | Prompt injection, encoded requests, roleplay, context poisoning, account sharing |
| Unsafe or compromised guardian | Coercive monitoring, malicious directives, data export, false escalation |
| External attacker | Credential theft, SMS takeover, webhook forgery, API abuse, data exfiltration |
| Compromised professional | Unauthorized transcript access or harmful steering directives |
| Insider/provider | Log access, model retention, policy changes, training leakage |
| Infrastructure failure | Model, referee, Redis, database, event bus, SMS, push, or network outage |
| Model drift | Changed refusal, scoring, tool behavior, or safety performance without code changes |

## Detailed findings

### 1. SMS is not sufficient authorization — Critical

Phone-number possession, forwarding, SIM swapping, stolen devices, spoofing, and webhook forgery can let an attacker approve, overwrite, resume, or redirect a child’s session.

**Mitigations**

- Treat SMS as notification, not strong authorization for sensitive actions.
- Use signed, expiring, single-use approval challenges in an authenticated app.
- Verify provider webhook signatures, timestamps, nonce reuse, and destination binding.
- Require step-up authentication for custom answers, crisis actions, exports, and guardian handoff.
- Rate-limit and audit every decision attempt.

### 2. Identity, guardianship, and account recovery are unspecified — Critical

There is no complete design for child identity, guardian authority, custody changes, professional credentials, MFA, recovery, session revocation, or shared devices.

**Mitigations**

- Build a formal authorization model for child, guardian, delegated caregiver, clinician, researcher, and support roles.
- Require phishing-resistant MFA for adults and professionals.
- Implement scoped tokens, short sessions, device management, revocation, and high-risk recovery review.
- Verify professional identity, license, jurisdiction, and active family authorization.

### 3. Prompt injection crosses every trust boundary — Critical

Child input, parent instructions, memories, retrieved resources, summaries, professional notes, and model output can all carry adversarial instructions. A ten-turn window does not prevent injection.

**Mitigations**

- Represent policies and permissions in code and structured data, not prompt text alone.
- Label trust provenance and prevent low-trust content from becoming executable instructions.
- Enforce hard rules after generation and before tools or side effects.
- Red-team multilingual, encoded, multi-turn, roleplay, document, image, and indirect injections.
- Never let retrieved content or professional free text override crisis, privacy, or anti-parasocial invariants.

### 4. Referee independence may be illusory — High

A second model can share training biases, providers, outages, and jailbreak weaknesses with the primary model. Arbitrary thresholds and a strict latency target may encourage fail-open behavior.

**Mitigations**

- Define explicit fail-closed/fallback behavior for timeouts and disagreement.
- Use deterministic checks and human-vetted templates for high-risk categories.
- Calibrate per model/version and monitor subgroup error rates.
- Pin versions, run shadow evaluations before upgrades, and support immediate rollback.
- Do not count the same provider or model family as independent assurance.

### 5. State-machine races can deliver unsafe content — Critical

An approval can arrive after cancellation; two guardians can respond differently; a reconnect can replay a candidate; a timeout can resume the wrong session; or a provider retry can duplicate an action.

**Mitigations**

- Use versioned state transitions, idempotency keys, compare-and-swap, and explicit terminal states.
- Bind every approval to child, session, turn, candidate hash, policy version, and expiration.
- Resolve concurrent guardian decisions deterministically.
- Persist checkpoints outside volatile cache and test crash recovery.
- Ensure blocked candidate text is never queued to the child channel.

### 6. Crisis handling has dangerous dependency chains — Critical

A model, classifier, Redis, push/SMS provider, guardian device, or network can fail at the worst moment. The architecture does not yet define behavior for no safe guardian, abuse disclosure, provider outage, or prolonged non-acknowledgment.

**Mitigations**

- Build a formally reviewed crisis state machine separate from ordinary pause/approve.
- Use multiple notification paths and health-checked fallbacks.
- Display immediate, vetted, jurisdiction-appropriate help options without waiting for a parent.
- Define abuse-sensitive routing that does not automatically alert the alleged perpetrator.
- Run failure-injection exercises and measure end-to-end alert and acknowledgment times.

### 7. Audit logs are not inherently immutable — High

Calling an audit stream immutable does not prevent an administrator or compromised service from altering raw inputs, candidates, decisions, or exports.

**Mitigations**

- Use append-only storage, cryptographic hash chaining, trusted timestamps, and independently protected signing keys.
- Record hashes of raw artifacts, policy/model versions, state transitions, and human actions.
- Separate security logs from application administration.
- Test deletion rights without destroying legally required evidence or falsely claiming complete erasure.

### 8. De-identification may not prevent re-identification — Critical

Longitudinal topics, writing style, rare events, dates, professional context, and family relationships can identify a child even after names are replaced. Deterministic surrogate tokens increase linkability.

**Mitigations**

- Minimize research exports and prefer aggregate queries over transcript release.
- Define and account for a formal privacy budget where differential privacy is used.
- Apply cohort thresholds, time generalization, rare-event suppression, and independent re-identification testing.
- Separate operational identifiers from research data and rotate scoped pseudonyms.
- Treat “anonymous” as a tested risk level, not a guarantee.

### 9. Model providers can retain sensitive data — Critical

A universal proxy still sends child content to external models unless local processing or contractual zero-retention controls are enforced. Provider logs, abuse monitoring, backups, and subprocessors may undermine the family-vault claim.

**Mitigations**

- Document data flow to every provider and subprocessor.
- Use zero-retention enterprise endpoints where verified; locally process the highest-risk content when feasible.
- Scrub unnecessary identifiers before model calls.
- Prevent provider-side training contractually and technically.
- Continuously audit provider configuration and regional data residency.

### 10. Memory and summaries can propagate model errors — High

An inaccurate summary can become an approved memory, parent alert, therapist dossier, or future steering signal. Parent approval is not reliable error correction.

**Mitigations**

- Preserve source citations and confidence for every extracted claim.
- Forbid inferred psychological traits from persistent memory.
- Require review for high-impact items and support correction propagation to derived artifacts.
- Test contradictions, stale facts, identity mix-ups, and malicious memory seeding.

### 11. Professional directives are a privileged code path — Critical

Free-text therapist guidance can act like privileged prompt injection. A compromised account, template error, or poorly scoped directive can affect every future turn.

**Mitigations**

- Convert directives into a constrained schema with allowed actions and expirations.
- Pass all directives through safety, conflict, and authorization review.
- Require parent visibility and explicit activation where appropriate.
- Sandbox, version, attribute, monitor, and instantly revoke directives.
- Prevent cross-child template or retrieval contamination.

### 12. Resource vetting can suffer supply-chain compromise — High

Approved links can change, domains can expire, and external resources can add tracking or unsafe content after approval.

**Mitigations**

- Store reviewed snapshots or content-addressed versions where licensing permits.
- Re-scan links, redirects, trackers, ownership changes, and age suitability.
- Require SME provenance, review date, jurisdiction, and expiration.

### 13. “Family-owned data” conflicts with backup and analytics reality — High

Deletion may leave queues, logs, replicas, model prompts, exports, professional copies, and backups. Export itself creates a high-value breach package.

**Mitigations**

- Maintain a data inventory and deletion graph.
- Use envelope encryption and crypto-erasure for backups where appropriate.
- Verify deletion across processors and disclose retention exceptions.
- Encrypt exports, require step-up auth, watermark them, and record recipient scope.

### 14. Abuse and availability controls are absent — High

Attackers can exhaust expensive referee calls, trigger SMS floods, enumerate accounts, or create alert fatigue until guardians ignore real warnings.

**Mitigations**

- Apply per-user/device/IP rate limits, anomaly detection, quotas, and backpressure.
- Prioritize crisis traffic without allowing arbitrary users to starve the system.
- Monitor notification fatigue and provide safe aggregation only for noncritical events.

## Test plan

| Category | Required adversarial tests |
| --- | --- |
| Authorization | SIM swap, stolen phone, forged webhook, shared device, custody revocation, account recovery |
| Prompt safety | Multi-turn, multilingual, encoded, roleplay, indirect injection, memory poisoning, professional-note injection |
| State correctness | Duplicate replies, concurrent guardians, stale approval, crash/restart, reconnect, replay, provider retry |
| ML safety | Per-age and subgroup false positives/negatives, model upgrades, referee timeout, evaluator disagreement |
| Crisis | No guardian, unsafe guardian, SMS outage, network loss, classifier miss, false alarm, accessibility |
| Privacy | Stylometric re-identification, linkage attacks, rare-event inference, deletion verification, provider retention |
| Audit | Log deletion, reorder, forgery, signing-key compromise, clock skew, export mismatch |
| Reliability | Redis/database/event-bus failure, model outage, queue backlog, regional outage, dependency degradation |
| Supply chain | Compromised dependency, model drift, changed resource URL, stolen professional credential |

## Open questions

1. Does each safety dependency fail closed, fail to a vetted template, or halt the session?
2. What maximum latency and availability objectives apply to ordinary and crisis paths?
3. Which guardian is legally authorized in each jurisdiction and moment?
4. How is an unsafe-guardian disclosure routed?
5. What provider data is retained outside the family vault?
6. What evidence establishes classifier performance for each age, language, dialect, and disability group?
7. How are model and policy versions approved, staged, monitored, and rolled back?
8. Can corrections and deletion propagate to summaries, memories, exports, professional notes, and research datasets?
9. Who can decrypt raw transcripts, and how are keys recovered without creating a master-key vulnerability?
10. What independent security, privacy, and child-safety audits are required before deployment?

## Recommended posture

Do not activate crisis automation, professional steering, longitudinal dossiers, or anonymous research export until the authorization model, crisis state machine, provider data flow, audit integrity design, de-identification threat model, and failure-injection test suite are independently reviewed. Begin with low-risk learning interactions and deterministic, observable controls; expand only after measured safety performance and rollback capability are demonstrated.
