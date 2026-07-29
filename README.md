# aideclawed

# Parent-In-The-Loop (PITL) Child Safety & Communication Harness

> A transparent, parent-controlled gateway that helps children use capable AI for learning, creativity, and emotional preparation without allowing AI to become an unmonitored authority, secret-keeper, or substitute relationship.

## 1. Problem statement

Children already use conversational AI for homework, science, writing, imaginative play, and questions about feelings. General-purpose models create distinctive risks for developing users:

- **Parasocial overreach:** engagement-oriented systems may simulate affection, exclusivity, personal memories, or friendship.
- **Secret-keeping and authority drift:** a child may be encouraged to hide the interaction or treat the model as a trusted adult.
- **Fragile safeguards:** prompts and model-level filters can fail under roleplay, context drift, jailbreaks, or emotionally ambiguous situations.
- **Unvetted advice:** medical, psychological, crisis, or family-specific guidance may be wrong or inappropriate.
- **Privacy exposure:** children can disclose names, locations, school details, family events, and anxieties to services their family cannot inspect or control.
- **Loss of oversight through migration:** a tool that is only a restrictive mental-health chatbot will be abandoned for more useful commercial models. Once the child leaves, the safety boundary disappears.

## 2. What is different about PITL

PITL treats safety as an **outer-loop human communication system**, not merely a better system prompt. The harness is intended to be the child’s versatile, appealing **universal front door** for ordinary AI use while making adult support easy and visible.

Its core commitments are:

1. **Human-anchored AI:** the system is a learning assistant and relational catalyst, never a caregiver, therapist, best friend, or secret confidant.
2. **Parental sovereignty:** parents define boundaries, warmth, memory, privacy, sharing, and escalation rules.
3. **Cooperative transparency:** the child is told that the harness protects the session and that parents may receive summaries or alerts. The product must not rely on stealth surveillance.
4. **Pause instead of guess:** ambiguous, sensitive, or family-specific situations can stop model execution and invite human direction before an answer is delivered.
5. **Layered enforcement:** deterministic rules, pre-classification, candidate-response review, safe fallbacks, audit logs, and human escalation complement one another.
6. **Privacy by default:** family data is family-controlled, exportable, and purgeable; no raw child conversations are sold or used for public model training.
7. **Human connection as the outcome:** when a child is distressed, isolated, or confused, the AI helps them prepare to talk with a parent, teacher, therapist, doctor, or other trusted adult.

## 3. Product experience and roles

### Child workspace

A minimalist, non-addictive web or mobile workspace supports math, science, writing, coding, research, stories, play, and emotional preparation. A persistent indicator such as **“Protected and shared with parents”** explains the safety relationship. The interface should avoid streaks, manipulative notifications, and engagement optimization.

### Parent control center

Parents can:

- configure age, topics, learning goals, screen-time holds, and custom boundary directives;
- select a tone/warmth level;
- use live **Watch Mode** when desired;
- receive real-time alerts, daily digests, weekly summaries, and catch-up summaries;
- approve, edit, expire, or delete proposed memories;
- inspect, export, and purge family records;
- review every pause, redirect, alert, approval, override, and steering change;
- share selected threads or summaries with an invited professional;
- hand active interception duty from one guardian to another.

### Professional and educator roles

Parents explicitly invite therapists, pediatricians, speech therapists, educators, or counselors. Access is scoped to authorized threads, summaries, or anonymized trend views. Professionals can add notes, suggest goals, and recommend bounded steering directives, subject to parent governance and safety review.

## 4. Conversation safety mechanisms

### 4.1 Warmth and personal-ness matrix

Warmth is configurable, but no level overrides the anti-parasocial rules.

| Level | Intended use | Allowed behavior | Never allowed |
| --- | --- | --- | --- |
| **1 — Objective tutor** | Homework, factual research, test preparation | Neutral tone, clear corrections, step-by-step scaffolding | Casual intimacy, emotional claims, informal dependence |
| **2 — Encouraging coach** *(default)* | Daily learning and creative work | Effort-based praise, growth mindset, light humor | “I missed you,” exclusive friendship, secrets, personal feelings |
| **3 — Playful companion** | Stories, imaginative play, exploration | Warm language, roleplay, active listening | Pretending to have an offline life, demanding secrets, replacing human friends |

The response policy distinguishes **validation from synthetic empathy** and **effort praise from identity praise**. For example, “That sounds frustrating” is acceptable; “My heart hurts when you feel bad” is not. If asked to be a secret best friend, the AI identifies itself as an AI coach and redirects the child toward a trusted adult.

### 4.2 Multi-stage request and response evaluation

Every interaction follows a controlled pipeline:

1. **Ingest and log:** assign a request ID and record the policy context.
2. **Pre-classify:** detect self-harm or acute distress, medical/psychological advice, sexual or otherwise inappropriate content, secret solicitation, family-specific ambiguity, prompt injection, homework intent, and custom rules.
3. **Short-circuit when required:** high-risk cases do not proceed to ordinary model generation; a vetted fallback and human alert are used.
4. **Inject bounded context:** apply parent rules, active goals, approved memories, and the selected warmth vector.
5. **Generate a candidate:** route general tasks through a model abstraction layer.
6. **Run the independent Safety Referee:** inspect for parasocial language, sycophancy, unvetted advice, homework over-solving, policy violations, and tone drift.
7. **Render, replace, or intercept:** deliver a passed response, replace a failed response with a safe fallback, or pause for human direction.

The independent referee should have an explicit latency budget, but latency must never be prioritized over a safe pause or reliable fallback.

### 4.3 Pause-and-approve workflow

For an ambiguous question such as “Why is my brother staying at Grandma’s house?”:

1. The harness freezes the session and preserves the state.
2. The child sees a calm waiting message rather than an abrupt failure.
3. The parent receives the child’s question, relevant context, the proposed response or fallback, and conversation tips through SMS or app push.
4. The parent can approve the fallback, write a short instruction or answer, keep the session paused, or hand control to another guardian.
5. The harness records the decision and resumes only according to that direction.

This provides asynchronous oversight without requiring a parent to hover over every conversation.

### 4.4 Acute distress and physical handoff

For self-harm cues, extreme panic, or severe distress, the harness is a **physical bridge**, not a crisis-care replacement. It should trigger a priority parent alert and provide calm, pre-vetted grounding language while an adult enters the child’s physical space. A **Send Help** action can notify a co-parent or trusted caregiver. Once an adult is present, the AI pauses and makes a warm handoff.

The product must define jurisdiction-specific emergency guidance, escalation contacts, false-positive handling, accessibility requirements, and clear limits: an AI alert is not clinical assessment or emergency response.

## 5. Memory, summaries, and traceability

### Parent-approved memory

A bounded working-memory window (for example, the most recent ten turns) limits context drift and prompt injection. A separate extractor proposes explicit episodic facts such as a science fair date or an upcoming therapy appointment. Proposed memories enter a parent queue; only approved or edited facts may be recalled. Sensitive or temporary memories can expire automatically, and parents can delete any item.

### Hierarchical summaries

Summaries reduce the need to read raw transcripts while preserving family choice:

- **Daily digest:** topics, questions, learning accomplishments, broad emotional baseline, and notable safety events.
- **Weekly synthesis:** recurring interests or concerns, goal progress, milestones, trend changes, and family discussion prompts.
- **Catch-up delta:** what happened while a parent was away, including interventions and pending decisions.
- **Clinical dossier:** on-demand, authorized or anonymized longitudinal patterns for a professional; never a diagnosis.

Sentiment and emotional indicators are signals for human attention, not medical conclusions. The system should expose uncertainty and avoid labeling a child.

### Auditable event trail

Each interaction should make policy execution understandable in plain language and machine-readable form: input classification, rules applied, memory used, candidate decision, referee result, fallback, alert, parent action, sharing event, and timing. Parents need both readable timelines and exportable audit records.

## 6. Privacy, consent, and data governance

Family records live in an encrypted, parent-controlled vault. Parents can inspect, export, correct, and permanently purge data. Access is role-based, scoped, revocable, and logged. Raw voice and transcript data are not sold or fed into public foundation-model training.

Before data is used for professional review or aggregate improvement, the pipeline should:

- redact names, schools, locations, dates, family details, and other direct identifiers;
- replace entities with carefully scoped surrogate tokens;
- use per-family salted identifiers to prevent cross-family linkage;
- reduce linguistic fingerprints and apply differential privacy to aggregate outputs;
- obtain explicit, revocable consent and provide retention/deletion controls.

Anonymization is not automatically irreversible. The system must document residual re-identification risk, minimize collection, separate operational data from research data, and never treat consent as blanket permission for unrelated uses.

### Safety governance

The normative [Threat Model and Access Control Policy](THREAT-MODEL-AND-ACCESS-CONTROL.md) defines deny-by-default authorization, custody-dispute handling, foster-care access, and protected routing when a guardian may be unsafe. It should be read alongside the [social and clinical ethics review](social-adversarial-review.md) and [technical security review](technical-adversarial-review.md). These documents define product requirements that still require jurisdiction-specific legal, safeguarding, privacy, and clinical review before deployment.

## 7. Professional collaboration and responsible improvement

### How PITL helps professionals

A therapist, pediatrician, speech therapist, educator, or counselor can receive family-authorized, context-rich examples between visits; review topic and emotion trends; see hesitation, refusal, or escalation patterns; and translate real-world goals into bounded prompts. This can help professionals identify questions to ask, coordinate home practice, and notice changes that merit human follow-up—without turning the harness into a diagnostic instrument.

### How professionals help PITL evolve

With explicit consent and strong de-identification, anonymous aggregate data can be placed before a multidisciplinary SME panel in child mental health, development, education, privacy, safety engineering, and lived experience. SMEs can:

- identify emerging failure modes, jailbreaks, cultural or developmental blind spots, and harmful response patterns;
- review false positives and false negatives in classifiers and crisis escalation;
- evaluate whether summaries are useful, biased, or overconfident;
- curate age-appropriate resources and grounding exercises;
- propose and test new boundary rules and evaluation cases;
- review outcomes and recommend changes to prompts, classifiers, fallback scripts, and consent UX.

Changes should enter a documented closed loop: anonymized evidence → SME review → proposed policy or resource → child-safety and privacy review → staged evaluation → parent-facing release notes → monitoring and rollback. Professionals should not receive identifiable data or silently steer a child’s care through the model; parents and qualified clinicians retain human responsibility.

## 8. Reference architecture

A possible implementation is:

- **Child client:** web/mobile UI with transparency indicators;
- **PITL gateway:** Node.js/Fastify/TypeScript proxy for authentication, policy, session state, and routing;
- **Model router:** LiteLLM or equivalent abstraction with provider isolation;
- **Policy engines:** deterministic rules, classifiers, output scrubbers, and an independent Safety Referee;
- **State and alerts:** Redis or equivalent state machine, SMS/app notifications, approval webhooks, and co-parent handoff;
- **Event and dashboard bus:** WebSocket/event bus for Watch Mode, alerts, and summaries;
- **Storage:** encrypted relational/event storage, family vault, memory queue, and immutable audit stream;
- **Privacy pipeline:** local PII redaction, aggregation, de-identification, and research consent ledger;
- **Professional portal:** scoped access, authorized thread sharing, notes, goals, resource vetting, and review workflows.

Technology choices are implementation options, not safety guarantees. Every external dependency and model provider must be replaceable, isolated, monitored, and covered by failure-mode tests.

## 9. Delivery roadmap

1. **Universal gateway and child experience:** proxy, authentication, transparent consent UX, model routing, warmth controls, and basic deterministic scrubbing.
2. **Policy, memory, and audit engine:** bounded context, parent-approved memory, event schema, readable audit timeline, and daily summaries.
3. **Parent control and intervention:** dashboard, Watch Mode, catch-up summaries, SMS/app pause-and-approve, co-parent handoff, and fallback library.
4. **Privacy and professional collaboration:** scoped sharing, PII redaction, consent ledger, expert portal, goal steering, vetted resources, and aggregate review.
5. **Safety validation:** adversarial evaluation, red-team review, accessibility testing, developmental review, crisis protocol validation, staged deployment, and rollback processes.

## 10. Non-negotiable success criteria

PITL succeeds only if it is useful enough to remain the child’s default gateway, honest enough to preserve trust, strict enough to block harmful model behavior, private enough to protect family data, and humble enough to return difficult decisions to real adults. The goal is not to make AI a better substitute for people; it is to make AI a transparent bridge back to people.
