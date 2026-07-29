# Adversarial Social, Child-Development, Clinical Ethics, and Consent Review

**Review date:** 2026-07-28  
**Scope:** Consolidated PITL vision in `README.md`

## Executive concerns

1. **Transparency can still be surveillance.** A badge does not create meaningful child assent, control, or understanding. Continuous logging, sentiment analysis, parent summaries, and professional review may suppress disclosure and damage trust.
2. **“Relational catalyst” can become unlicensed counseling.** Deciding when a child is isolated, anxious, or ready to disclose to an adult is clinically consequential even when the product says it is not therapy.
3. **Sentiment trends may become pseudo-diagnoses.** Labels such as anxiety spike, withdrawal, or therapy hesitation can change how adults treat a child and create self-fulfilling interpretations.
4. **Crisis assumptions are unvalidated.** The design assumes a safe and reachable guardian, reliable messaging, accurate classification, and a beneficial grounding script. Failure can delay qualified help.
5. **The governance model assumes parents are safe.** This fails for abuse, family conflict, foster care, custody disputes, unsafe disclosure, or guardians who weaponize monitoring.
6. **Professional steering has an accountability gap.** A recommendation translated into an AI directive can shape behavior outside a clinical session without clear authorship, review, consent, or liability.
7. **Anti-parasocial wording does not prevent attachment.** Consistent, responsive, daily interaction can create functional dependence even if the AI never says “I love you.”

## Detailed findings

### 1. Child assent is under-specified — Critical

Parent consent alone does not tell a child what is collected, inferred, summarized, shared, or retained. Children of different ages will understand “protected and shared” differently, and the design gives them no obvious way to inspect or contest summaries.

**Mitigations**

- Design age-banded explanations and recurring assent checks.
- Show a child-readable “what adults can see” view.
- Separate consent for transcripts, summaries, trend analysis, professional sharing, and research.
- Give children a process to flag inaccurate summaries and ask a safe independent adult for help.

### 2. Monitoring may reduce honest disclosure — High

A child who knows every interaction can reach a parent may avoid discussing abuse, identity, sexuality, family conflict, or fear of a guardian. The highest-risk children may therefore produce the least useful safety signal.

**Mitigations**

- Define exceptions for unsafe-guardian scenarios with child-safety and legal experts.
- Support carefully governed confidential or limited-disclosure pathways appropriate to age and jurisdiction.
- Never promise confidentiality the system cannot provide.
- Study whether monitoring moves risky conversations to less safe platforms.

### 3. Family structures and conflicting authority — Critical

The design does not resolve divorced guardians with conflicting rules, foster care, temporary caregivers, restraining orders, differing religious values, or a parent who is the source of harm.

**Mitigations**

- Model legal guardianship, custody scope, delegated caregivers, and prohibited contacts explicitly.
- Require conflict-resolution rules that prioritize the child’s safety and lawful authority.
- Provide independent safeguarding escalation rather than automatically notifying a potentially unsafe adult.

### 4. Functional attachment remains likely — High

Daily responsiveness, personalization, memory, warmth, and availability can produce attachment without explicit friendship language. A universal gateway can increase exposure and dependence.

**Mitigations**

- Measure behavioral dependence, not only forbidden phrases.
- Add healthy disengagement, session pacing, and real-world activity prompts.
- Commission longitudinal developmental research across age groups and neurodiversity.
- Avoid claims that linguistic anti-parasocial rules solve attachment.

### 5. Emotional analytics can label children — High

Sentiment models are sensitive to dialect, disability, culture, age, humor, and context. Parent dashboards can make uncertain inferences appear objective.

**Mitigations**

- Present observations and uncertainty, never diagnostic labels.
- Publish subgroup performance and false-positive/negative rates.
- Require corroborating human observation before action.
- Let families disable nonessential emotional inference without losing core safety functions.

### 6. Memory approval may become narrative control — Medium

Parent-approved memory prevents indiscriminate retention but can also let adults define the child’s remembered story. Expiration may create confusing discontinuities; persistent sensitive memory can re-traumatize.

**Mitigations**

- Let children view age-appropriate memories and request correction or deletion.
- Distinguish logistical facts from emotional interpretations.
- Require purpose, expiration, source, and approver metadata.
- Never store inferred diagnoses or personality traits as facts.

### 7. Professional portal creates duty ambiguity — High

A professional may encounter abuse or imminent-danger evidence. It is unclear when the professional is providing care, how quickly they must respond, what mandatory reporting applies, and whether an anonymized record can be reconnected to the child.

**Mitigations**

- Define portal use, response times, emergency limitations, and jurisdictional duties in contracts and UX.
- Verify credentials and care relationships.
- Distinguish research review from clinical care.
- Preserve authorship and require parent/child disclosure before steering becomes active, except where law requires otherwise.

### 8. Crisis bridge may delay qualified response — Critical

SMS delay, unreachable parents, network failure, classifier error, or an unsafe caregiver can break the physical handoff. Grounding language can be mistaken for crisis counseling.

**Mitigations**

- Develop protocols with licensed crisis specialists and jurisdictional counsel.
- Provide parallel access to qualified crisis resources and clear non-clinical limits.
- Define what happens when no safe adult acknowledges the alert.
- Test accessibility, language, disability, false alarms, and adverse events.
- Do not make universal automatic emergency escalation claims without legal and empirical validation.

### 9. Equity and accessibility are missing — High

The design assumes smartphones, reliable SMS/data, English literacy, technically capable parents, conventional communication, and access to professionals. Classifiers may perform differently for dialects and disabilities.

**Mitigations**

- Support low-connectivity, multilingual, screen-reader, AAC, and shared-device use.
- Include neurodivergent children and disabled caregivers in participatory design.
- Measure outcomes by language, race, disability, age, and socioeconomic status.
- Avoid making professional features the only route to safety.

### 10. The universal-gateway premise is unproven — Medium

Children may use PITL for homework but move emotionally sensitive conversations to unrestricted tools. The family may then overestimate coverage.

**Mitigations**

- Describe coverage honestly.
- Research migration behavior and reasons for bypass.
- Evaluate usefulness without increasing manipulative engagement.
- Teach transferable AI literacy rather than depending on a single controlled product.

## Severity summary

| Area | Severity |
| --- | --- |
| Unsafe-guardian and family-governance assumptions | **Critical** |
| Crisis-response reliability | **Critical** |
| Child assent and surveillance asymmetry | **Critical** |
| Sentiment pseudo-diagnostics | **High** |
| Functional attachment | **High** |
| Professional accountability | **High** |
| Equity and accessibility | **High** |
| Memory continuity and narrative control | **Medium** |
| Universal-gateway effectiveness | **Medium** |

## Open research questions

1. Do children experience visible monitoring as protection, surveillance, or both at different ages?
2. Does parent-facing sentiment analysis improve outcomes, or increase anxiety and conflict?
3. What are crisis-classifier false-positive and false-negative rates by age, dialect, disability, and culture?
4. Does routine use create functional attachment despite anti-parasocial language?
5. Which controls can children meaningfully understand and exercise?
6. How should the system respond when the parent is the alleged source of harm?
7. Does the gateway reduce use of unrestricted AI or merely displace sensitive conversations?
8. How should therapist-authored directives be reviewed, explained, expired, and audited?
9. What adverse-event and independent ethics oversight is required before trials involving vulnerable children?

## Recommended posture

Begin only with narrowly scoped, low-risk learning functions and participatory research. Require independent child-development, safeguarding, disability, privacy, and clinical-ethics review before enabling longitudinal emotional analytics, crisis workflows, professional steering, or research-data sharing. This review identifies risks to resolve; it is not a recommendation to abandon the project.
