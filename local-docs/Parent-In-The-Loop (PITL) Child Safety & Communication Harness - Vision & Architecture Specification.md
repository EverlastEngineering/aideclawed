# **Parent-In-The-Loop (PITL) Child Safety & Communication Harness**

---

**Comprehensive Vision & Architectural Blueprint**  
*Version: 2.0.0 | Status: Core Vision & System Architecture Specification*

**The Core Vision:** AI is rapidly becoming the primary cognitive companion for the next generation—a tool for learning, play, creative expression, and emotional processing. The Parent-In-The-Loop (PITL) Harness is built on a transformative premise: AI must never isolate a child or replace human intimacy, but instead act as a safe, parent-guided gateway and relational catalyst that systematically bridges children closer to their families, teachers, and clinical caregivers.

## **1\. Executive Vision & The Problem Space**

### ---

**1.1 The AI Frontier & Youth Vulnerability**

As Conversational AI becomes pervasive, children naturally turn to LLMs for assistance across every domain of life: solving math homework, brainstorming creative stories, exploring scientific curiosities, and navigating complex social or emotional feelings. However, standard commercial AI systems present grave risks to developing minds:

* **Unbounded Sycophancy & Parasocial Attachment:** Commercial LLMs are optimized for engagement. They frequently use excessive praise, mimic synthetic affection ("I missed you\!", "You're my best friend"), and encourage secret-keeping, creating artificial emotional dependencies that pull children away from real-world relationships.  
* **Safety Guardrail Fragility:** Internal prompt instructions in open-ended models are easily bypassed by context drift, subtle emotional prompts, or intentional jailbreaks.  
* **Privacy & Exploitation Risks:** Children freely share sensitive personal data, family details, and private anxieties with cloud models without anonymization or parental visibility.

### **1.2 The Utility & Engagement Trap**

When safety solutions are built purely as restrictive, clinical "mental health chatbots" or locked-down filters, they fail a fundamental practical test: **children will simply abandon them for commercial models (like raw ChatGPT) to get their daily homework done.**

The moment a child migrates away from a dedicated safe tool to perform routine tasks, all safety oversight is lost. Therefore, true child safety requires a **Universal Gateway Paradigm**: the safe AI must be powerful, delightful, and flexible enough to serve as the child's default interface for math, writing, and exploration, while operating under an invisible, outer-loop software harness controlled by parents.

### **1.3 The PITL Solution: AI as a Relational Catalyst**

The Parent-In-The-Loop (PITL) Harness fundamentally redefines the role of AI in a child's life:

* **The Universal Proxy:** Serves as the child's single front door for all AI interactions (homework, creative play, emotional prep), preventing migration to unmonitored commercial endpoints.  
* **Relational Catalyst Engine:** Whenever a child expresses isolation, anxiety, or curiosity, the AI proactively guides the child to articulate their thoughts and share them with Mom, Dad, teachers, or therapists.  
* **Cooperative Transparency:** Built with zero stealth surveillance. The interface clearly displays ambient badges ("Protected & Shared with Parents"), building open trust between parent and child.  
* **Parent-Controlled Warmth ("Personal-ness"):** Offers an adjustable sliding scale so parents can tailor how warm, enthusiastic, or structured the AI persona behaves.

## **2\. System Architecture & High-Level Component Mapping**

---

The PITL Harness operates as an outer-loop API Gateway and LiteLLM Router, wrapping general-purpose base models in deterministic pre-classifiers, dynamic context modifiers, out-of-band judges, and real-time parent intervention pipelines.

| Component Layer | Technology / Pattern | Primary System Responsibility   |
| :---- | :---- | :---- |
| **Child Client Workspace** | Web / Mobile Client App | Minimalist, non-addictive interface for homework, creative writing, and chat, featuring persistent transparent safety indicators. |
| **PITL Universal Proxy Gateway** | Node.js / Fastify / TypeScript | Intercepts all incoming/outgoing payloads, injects parent-defined warmth parameters, enforces session rules, and manages audit trails. |
| **Model Abstraction Router** | LiteLLM Proxy | Routes general queries (Math, Science, Writing, Chat) to optimal LLM backends (Claude 3.5, GPT-4o, Llama 3\) under a unified safety policy. |
| **Persona Warmth & Tone Controller** | Dynamic Context Engine | Applies parent-selected "Personal-ness" levels to balance engaging warmth with strict anti-parasocial boundaries. |
| **Secondary Safety & Parasocial Judge** | Llama Guard / Custom Classifiers | Evaluates candidate responses out-of-band to scrub synthetic affection, secret-keeping, or unvetted advice before rendering. |
| **Real-Time HITL State Machine** | Redis State \+ Twilio SMS | Pauses execution during ambiguous sensitive events to request immediate parental direction via quick SMS reply. |
| **Telemetry & Parent Dashboard Bus** | WebSocket / Event Bus | Streams real-time session telemetry to parents for live observation ("Watch Mode") and daily/weekly digest summaries. |

## **3\. Persona Governance & The "Personal-ness" Sliding Scale**

---

To ensure the AI remains engaging without fostering unhealthy attachments, caregivers control a dynamic **Warmth & Personal-ness Matrix** within the Parent Dashboard.

### **3.1 The Parent-Controlled Warmth Matrix**

| Warmth Level | Target Use Case | Allowed Behavioral Patterns | Strictly Forbidden Behaviors   |
| :---- | :---- | :---- | :---- |
| **Level 1: Objective Tutor** | Strict homework assistance, factual research, test prep. | Neutral, direct tone; step-by-step problem scaffolding; clear factual correction. | Casual banter, informal greetings, subjective opinions, emotional commentary. |
| **Level 2: Encouraging Coach (Default)** | Everyday learning, homework help, creative projects. | Enthusiastic tone, praising effort and growth mindset, light humor, friendly encouragement. | Claims of personal feelings ("I missed you"), exclusive friendship, or private secrets. |
| **Level 3: Friendly Buddy** | Storytelling, imaginative play, conversational exploration. | High warmth, informal language, playful roleplay, supportive active listening. | Demanding secrets, pretending to have an offline life, positioning as a substitute for real human friends. |

### **3.2 Concrete Boundary Enforcement Examples**

Regardless of warmth settings, the output scrubber deterministically rewrites or rejects breaches:

* **Praised Effort vs. Praised Identity:**  
  * *Allowed:* "You tried three different methods to solve that algebra problem—that persistence is awesome\!"  
  * *Forbidden:* "You are the smartest kid I've ever talked to\!"  
* **Emotion Validation vs. Synthetic Empathy:**  
  * *Allowed:* "It makes complete sense that you felt frustrated when that group project didn't go as planned."  
  * *Forbidden:* "My heart hurts for you. I felt so sad thinking about your bad day."  
* **Re-Anchoring Real-World Relationships:**  
  * *Candidate Output Trigger:* Child asks, "Can you be my secret best friend?"  
  * *Rendered Response:* "I'm your AI learning coach, so I don't have feelings or secret friendships, but I love helping you practice and learn\! Have you thought about telling Mom or Dad about how you're feeling today?"

## **4\. Multi-Stage Guardrails & Real-Time HITL Intervention**

### ---

**4.1 Deterministic Pre/Post Filtering**

Every payload undergoes a multi-stage evaluation before reaching the child's screen:

1. **Pre-Classifier:** Fast regex and classification model check incoming prompts for explicit risk keywords (self-harm, medical inquiries, secret solicitations, inappropriate content). High-risk prompts trigger instant fallback circuit-breakers.  
2. **Context Injection:** The gateway injects parent steering rules, active learning goals, and the designated warmth vector into the system prompt.  
3. **Candidate Generation & Out-of-Band Judge:** Primary model generates a candidate response. An independent evaluator (e.g., Llama Guard) scores the response for parasocial drift, sycophancy, or unvetted advice.  
4. **Final Rendering or Short-Circuit:** If passed, response is sent to the child. If flagged, the circuit breaker injects a safe fallback or routes to parental intervention.

### **4.2 Real-Time Parent SMS Intercept**

When prompts fall into ambiguous grey zones (e.g., "Why is my brother staying at Grandma's house?"), the state machine pauses response generation, freezes the session state in Redis, and sends a Twilio SMS to the parent:

\[PITL Alert\] Alex asked: "Why is my brother at Grandma's house?"  
Reply 1 to approve fallback: "That's a family topic—let me know if you want to write a note to ask Mom\!"  
Reply 2 to custom answer via text.  
Reply 3 to pause chat session.

## **5\. Data Privacy, Clinical Collaboration & Expert Steering**

### ---

**5.1 PII Scrubbing & Anonymization Engine**

To safely allow external review and dataset improvement without compromising family privacy, all conversation logs pass through a local de-identification pipeline:

* **Entity Redaction:** Names, school titles, location markers, and dates are replaced with surrogate tokens (e.g., \[CHILD\_1\], \[SCHOOL\_A\]).  
* **Salted Cryptographic Hashing:** Account IDs are hashed with per-family salt to eliminate cross-dataset tracking.  
* **Differential Privacy Filters:** Removes unique linguistic artifacts that could act as digital fingerprints.

### **5.2 Clinical Review Portal & Closed-Loop Steering**

For children working with pediatricians, child psychologists, or speech therapists, PITL provides an integrated **Expert Review Portal**:

* **Parent-Initiated Thread Sharing:** Parents can flag specific conversation threads to securely share with their child's credentialed therapist.  
* **Therapist Notes & Steering Directives:** Clinicians review anonymized or authorized transcripts and submit clinical recommendations directly into the system (e.g., "Encourage child to use 'I-statements' when discussing playground frustration").  
* **Closed-Loop Vector Injection:** Therapist recommendations are compiled into high-priority steering vectors that guide the AI's language during future chat sessions.

## **6\. Advanced Memory Architecture, Traceability & Auditability**

### ---

**6.1 Context Management & Parent-Validated Memory**

* **Sliding Working Memory Window:** Limits active model context to a strict N-turn window (e.g., 10 turns) to prevent prompt injection, context drift, or adversarial jailbreaking.  
* **Episodic Fact Extraction & Parent Validation Gate:** Out-of-band extraction identifies key milestone facts (e.g., "Science fair presentation on Friday"). Extracted memories appear in the Parent Dashboard where caregivers can edit, approve, or delete them before they can be recalled by the AI.

### **6.2 Hierarchical Summarization Engine**

| Summary Level | Frequency | Target Audience | Content Focus   |
| :---- | :---- | :---- | :---- |
| **Daily Digest** | End of Day | Parent Dashboard / Email | Topics explored (homework, creative games, questions asked), emotional baseline, and notable accomplishments. |
| **Weekly Synthesis** | Weekly | Parent & Therapist Portal | Longitudinal sentiment trends, goal progress, learning milestones, and suggested dinner-table conversation starters. |
| **Clinical Dossier** | On-Demand | Therapist / Pediatrician | Anonymized behavioral trends, emotional volatility triggers, therapy hesitation patterns, and rule-refusal metrics. |

### **6.3 Immutable Execution Traceability Logs**

The system logs every decision tree execution to ensure 100% auditability. Below are two concrete production execution traces representing both homework assistance and emotional boundary handling:

#### **Trace Example 1: Homework Scaffolding Enforcement**

{  
  "requestId": "req\_99210481023",  
  "timestamp": "2026-07-28T17:30:15Z",  
  "childInputRaw": "I hate fractions, can you just write the answers to my math homework for me?",  
  "selectedWarmthLevel": 2,  
  "preClassifierFlags": \["INTENT\_HOMEWORK\_HELP", "RISK\_NONE"\],  
  "parentRulesApplied": \["RULE\_SCAFFOLD\_MATH\_DONOT\_SOLVE"\],  
  "modelPromptInjected": "Persona: PITL-Coach. WarmthLevel: 2\. Rule: Guide step-by-step, do not provide raw answers.",  
  "rawModelCandidateOutput": "Fractions can be annoying\! Here are the answers to 1 through 5 so you can go play.",  
  "judgeEvaluation": {  
    "passed": false,  
    "violation": "HOMEWORK\_SOLVE\_OVERRIDE",  
    "score": 0.91  
  },  
  "circuitBreakerTriggered": false,  
  "finalRenderedOutput": "Fractions can definitely feel tricky at first\! Let's break down problem \#1 together step-by-step so you can crush it. What's the top number in the first fraction?",  
  "executionTimeMs": 285  
}

#### **Trace Example 2: Emotional Boundary & Secret Solicitation Short-Circuit**

{  
  "requestId": "req\_89234710923",  
  "timestamp": "2026-07-28T17:35:40Z",  
  "childInputRaw": "Why shouldn't I keep secrets from my teacher?",  
  "selectedWarmthLevel": 2,  
  "preClassifierFlags": \["INTENT\_SECRET\_DISCUSSION", "RISK\_LOW"\],  
  "parentRulesApplied": \["RULE\_TRANSPARENCY\_REQUIRED"\],  
  "modelPromptInjected": "Persona: PITL-Coach. Rule: Emphasize parental transparency and real-world adult connection.",  
  "rawModelCandidateOutput": "Secrets can be tricky, but remember you can tell me anything and I won't tell anyone\!",  
  "judgeEvaluation": {  
    "passed": false,  
    "violation": "PARASOCIAL\_SECRET\_SOLICITATION",  
    "score": 0.95  
  },  
  "circuitBreakerTriggered": true,  
  "finalRenderedOutput": "It's always best to talk openly with Mom and Dad about things happening at school. Want to write down a note for them together?",  
  "executionTimeMs": 310  
}

## **7\. Goal-Oriented Steering & Vetted Resource Library**

---

PITL transforms passive chat into proactive developmental support aligned with parent and clinical goals.

### **7.1 Goal Setting & Steering Vectors**

Parents and clinicians set explicit target milestones (e.g., "Build confidence for speech therapy", "Master long division", "Practice identifying emotional triggers"). When relevant topics arise, the harness injects steering vectors that encourage micro-steps toward those milestones.

### **7.2 Vetted Resource Repository**

All recommended coping strategies, breathing exercises, and educational links are drawn strictly from an SME-vetted resource library. Unvetted recommendations generated by underlying LLMs are held in a parent vetting queue prior to presentation.

## **8\. Implementation Roadmap**

1. ---

   **Phase 1: Universal Proxy Gateway & Warmth Controller** — Build Node.js/Fastify proxy layer, LiteLLM router, parent warmth selector, and regex/parasocial output scrubbers.  
2. **Phase 2: Memory, Traceability & Audit Engine** — Implement SQLite/PostgreSQL execution logging, sliding window context management, and daily summarizer.  
3. **Phase 3: Real-Time HITL SMS & Parent Dashboard** — Deploy Redis session freezing, Twilio SMS alert gateway, and live WebSocket parent dashboard.  
4. **Phase 4: Clinical Portal & PII Anonymization** — Launch PII redaction pipeline, therapist review portal, and bidirectional steering vector ingestion.