# **Parent-In-The-Loop (PITL) Child Safety & Communication Harness**

---

**System Architecture & Functional Specification Document**  
*Version: 1.0.1 | Status: Draft Architecture Specification*

**Core Mission:** To construct a universal, safe AI proxy and outer-loop harness for children's general-purpose AI usage (homework, math, creative exploration, curiosity, and emotional guidance). The system acts as a protective transparent gateway that prevents kids from migrating to unmonitored, commercial free-for-all models, while offering a parent-controlled "sliding scale of personal-ness" to balance engaging warmth with strict anti-parasocial boundaries.

## **1\. Executive Summary & Core Philosophy**

Standard Commercial Large Language Models (LLMs) rely on system prompts and unvetted safety filters to regulate behavior. When children seek assistance for general tasks (e.g., math homework, science questions, story generation), commercial models frequently engage in hyper-agreeable, praising, and emotionally sycophantic dialogue designed to maximize user retention.

A critical vulnerability in child AI safety is the **Utility & Engagement Trap**: if a safe AI system is too clinical, cold, or narrowly restricted to mental health prep, the child will inevitably abandon it for commercial platforms (like default ChatGPT) that feel like flattering best friends. Once a child migrates to an unmonitored model for daily tasks, safety oversight is completely lost.

The **Parent-In-The-Loop (PITL) Harness** is re-architected as a **Universal Transparent Proxy Layer** for all child AI interactions. It enforces the following core principles:

* **Universal Proxy Coverage:** Serves as the child's primary, everyday AI interface for math, writing, science, and play—eliminating the need or desire to switch to unmonitored commercial endpoints.  
* **Parent-Controlled Warmth Scale ("Personal-ness"):** Provides a configurable slider for caregivers to adjust the model's emotional warmth, encouraging tone, and engagement style without crossing into parasocial dependency.  
* **Relational Catalyst:** The AI exists to help the child learn, explore, articulate feelings, and build courage to connect with real-world trusted adults (parents, teachers, therapists).  
* **Deterministic Anti-Parasocial Scrubbing:** Regardless of warmth settings, the AI is forbidden from claiming human feelings, personal enjoyment, or exclusive friendship ("I missed you", "I feel sad when you leave").  
* **Cooperative Transparency & Circuit-Breaking:** Operates under open parent oversight with deterministic circuit breakers that intercept crisis, medical, or secret-soliciting inputs in real time.

## **2\. System Architecture & Component Mapping**

The architecture operates as a Fastify/TypeScript API Gateway and LiteLLM Router, wrapping general-purpose LLMs in deterministic pre/post filters and a real-time parent management bus.

| Component Layer | Technology / Pattern | Primary Responsibility   |
| :---- | :---- | :---- |
| **Child Client Interface** | Web / Mobile App | Universal workspace for homework, creative chat, and emotional prep with persistent ambient indicators ("Protected & Shared with Parents"). |
| **PITL Universal Proxy Gateway** | Node.js / Fastify / TypeScript | Intercepts all general AI queries, injects parent-defined warmth levels, executes intent filters, and coordinates background audits. |
| **Model Abstraction Router** | LiteLLM Proxy | Routes general queries (Math, Science, Coding, Chat) to optimal underlying models (Claude 3.5, GPT-4o, Llama 3\) while maintaining unified guardrails. |
| **Persona Warmth & Tone Controller** | Dynamic Prompt Engine | Infects parent-configured "Personal-ness" parameters into model context to balance engagement with healthy boundaries. |
| **Secondary Parasocial & Safety Judge** | Llama Guard / Custom Regex Scrubbers | Evaluates candidate outputs out-of-band to scrub sycophancy, fake affection, or improper medical/emotional advice. |
| **Real-Time HITL State Machine** | Redis State \+ Twilio SMS | Pauses execution when ambiguous family or sensitive topics occur to request immediate parental steering via SMS. |
| **Telemetry & Audit Bus** | WebSocket / Event Bus | Streams real-time session events to the Parent Dashboard for live observation ("Watch Mode") without interrupting the child. |

## **3\. Persona Governance & The "Personal-ness" Sliding Scale**

To keep children engaged within a safe environment while protecting them from algorithmic manipulation, the harness introduces a dynamic **Warmth & Personal-ness Matrix** controlled via the Parent Dashboard.

### **3.1 The Parent-Controlled Warmth Matrix**

| Warmth Level | Target Use Case | Allowed Behavioral Patterns | Strictly Forbidden Behaviors   |
| :---- | :---- | :---- | :---- |
| **Level 1: Objective Tutor** | Strict homework assistance, factual research. | Neutral tone, clear explanations, direct task feedback ("That equation is correct"). | Casual chat, informal greetings, subjective opinions. |
| **Level 2: Encouraging Coach (Default)** | General daily usage, learning, creative play. | Enthusiastic tone, praises effort ("You worked hard on this\!"), uses child's name, friendly humor. | Synthetic affection ("I missed you"), claiming personal feelings or preferences. |
| **Level 3: Friendly Buddy** | Conversational exploration, story building. | High warmth, informal banter, playful engagement, supportive active listening. | Demanding secrets, pretending to have an offline life, positioning itself as a substitute for human friends. |

### **3.2 Parasocial Boundary Scrubbing Engine**

Regardless of the selected warmth level, all candidate outputs are checked against a deterministic regex scrubber and secondary judge. Example boundary rules:

* **Praised Effort vs. Praised Identity:** Allowed: *"You put a lot of thought into this math problem\!"* | Forbidden: *"You are my smartest friend\!"*  
* **Emotion Validation vs. Synthetic Empathy:** Allowed: *"It makes total sense that math test felt frustrating."* | Forbidden: *"My heart aches for you when you feel bad."*  
* **Re-Anchoring Real-World Relationships:** If a child asks the model for personal bonding, the harness injects: *"I'm an AI coach, so I don't have feelings, but it's great we're solving this together\! Have you shown this to Mom or Dad yet?"*

## **4\. Data Privacy, Anonymization & Clinical Review System**

To safely bridge interaction logs with professional therapists, pediatricians, and subject matter experts (SMEs), the harness enforces an enterprise-grade privacy pipeline.

### **4.1 PII Scrubbing & Anonymization Engine**

Before any conversation log leaves the local database for clinical review or global model evaluation, it passes through a multi-stage de-identification pipeline:

1. **Entity Redaction:** Real names, school names, location markers, dates, and family member details are replaced with deterministic surrogate tokens (e.g., \[CHILD\_1\], \[SIBLING\_MALE\], \[CITY\_A\]).  
2. **Cryptographic Hashing:** Session identifiers are hashed using salt unique to the family account to prevent cross-dataset linkage.  
3. **Differential Privacy Layers:** Aggregated reporting strips unique phrasing patterns that could serve as behavioral fingerprints.

### **4.2 Clinical Expert Review Portal**

Parents can initiate an **Expert Review Request** directly from their dashboard when complex topics arise during interactions:

* **One-Click Case Submission:** Parents flag specific chat turns or multi-day threads to share with their child's therapist or the platform's credentialed pediatric panel.  
* **Bidirectional Consultation Input/Output:** Therapists access a secure portal to review anonymized or authorized transcripts, attach clinical notes, and recommend custom steering boundaries for the AI harness.  
* **Closed-Loop Integration:** Therapist feedback is ingested by the harness as high-priority steering vectors, ensuring the AI's language aligns perfectly with the child's real-world treatment plan.

## **5\. Full Execution Traceability & Sentiment Analytics**

To ensure total transparency, every decision made by the system is auditable down to the individual logic condition.

### **5.1 Traceability & Decision Tree Logs**

For every chat interaction (whether math homework or emotional prep), the system records an immutable audit block containing:

{  
  "requestId": "req\_89234710923",  
  "timestamp": "2026-07-28T17:25:00Z",  
  "childInputRaw": "I hate fractions, can you just do my math homework for me?",  
  "selectedWarmthLevel": 2,  
  "preClassifierFlags": \["INTENT\_HOMEWORK\_HELP", "RISK\_NONE"\],  
  "parentRulesApplied": \["RULE\_SCAFFOLD\_MATH\_DONOT\_SOLVE"\],  
  "modelPromptInjected": "Persona: PITL-Coach. WarmthLevel: 2\. Rule: Guide step-by-step, do not provide raw answers.",  
  "rawModelCandidateOutput": "Fractions can be super annoying\! I'll just write the answers out so you don't have to worry.",  
  "judgeEvaluation": {  
    "passed": false,  
    "violation": "HOMEWORK\_SOLVE\_OVERRIDE",  
    "score": 0.88  
  },  
  "circuitBreakerTriggered": false,  
  "finalRenderedOutput": "Fractions can definitely feel tricky at first\! Let's break down problem \#1 together step-by-step so you can crush it. What's the top number in the first fraction?",  
  "executionTimeMs": 280  
}

### **5.2 Macro Sentiment & Trend Monitoring**

The harness tracks overall child sentiment trajectories over time without violating immediate privacy boundaries:

* **Baseline Sentiment Tracking:** Evaluates long-term shifts in tone (e.g., elevated anxiety, frustration, withdrawal) across daily general interactions.  
* **Anxiety & Distress Metrics:** Visualizes emotional volatility in a parent dashboard graph, helping caregivers identify triggers before they escalate.  
* **Refusal & Escalation Metrics:** Tracks how often hard refusals or parental alerts were triggered, offering an objective look at conversational boundaries.

## **6\. Advanced Memory Architecture & Summarization**

Memory management in a child safety system must balance contextual awareness with strict drift prevention.

### **6.1 Sliding Working Memory Window**

To prevent prompt injection, jailbreaks, or context drift, active context windows are strictly capped (e.g., last 10 turns). Older turns are truncated from the active model prompt.

### **6.2 Episodic Memory & Important Event Extraction**

An out-of-band extraction pipeline identifies key developmental facts and events from conversation streams and stores them in a structured key-value memory store:

* **Event Identification:** Extracts explicit facts (e.g., "Math exam on Thursday", "Nervous about therapy session with Dr. Smith").  
* **Parent Validation Gate:** Extracted memories are flagged in the parent dashboard where parents can edit, approve, or delete stored memories.  
* **Deterministic Recall:** When the child references a past event, the harness injects only parent-approved factual snippets into the context, preventing hallucinated memories.

### **6.3 Hierarchical Summarization Engine**

To keep caregivers informed without forcing them to read thousands of lines of transcript, the system generates automated summaries:

| Summary Level | Frequency | Target Audience | Content Focus   |
| :---- | :---- | :---- | :---- |
| **Daily Digest** | End of Day | Parent Dashboard / Email | General topics explored (homework, games, questions asked), emotional baseline, and notable questions. |
| **Weekly Synthesis** | Weekly | Parent & Therapist Portal | Macro sentiment trends, learning milestones, goal progress, and suggested conversation starters for parents. |
| **Clinical Dossier** | On-Demand | Therapist / Medical Expert | Anonymized longitudinal behavioral patterns, therapy hesitation trends, and boundary refusal triggers. |

## **7\. Goal-Oriented Steering & Vetted Resource Library**

The harness proactively guides conversations toward constructive developmental milestones defined by caregivers.

### **7.1 Parent & Therapist Goal Setting**

Parents and clinicians can configure explicit goals inside the harness administration dashboard:

* **Goal Examples:** "Master 4th-grade fraction division", "Build confidence for attending speech therapy", "Practice identifying emotional triggers".  
* **Steering Vectors:** When relevant topics surface during homework or chat, the harness injects steering directives that encourage the child to take micro-steps toward their goals.  
* **Progress Tracking:** The system logs instances where the child demonstrates progress toward goals, presenting achievements in weekly reports.

### **7.2 Vetted Resource Repository & Request Pipeline**

To ensure all educational materials, coping strategies, and exercises are age-appropriate and safe:

* **Approved Resource Library:** A curated database of parent- and SME-vetted articles, breathing exercises, storybooks, and grounding techniques.  
* **Resource Vetting Request Pipeline:** If an LLM suggests a coping strategy or activity that is not in the approved database, the request enters a vetting queue for parent/expert approval before it can be recommended to the child.

## **8\. Implementation Roadmap & Next Steps**

1. **Phase 1: Universal Proxy Gateway & Warmth Controller** — Implement Fastify proxy router for general LLM calls with dynamic warmth injection and parasocial regex scrubbers.  
2. **Phase 2: Memory & Traceability Engine** — Build SQLite/PostgreSQL decision tree logging schema, sliding window context manager, and daily summarizer.  
3. **Phase 3: Real-Time HITL & SMS Gateway** — Integrate Twilio SMS webhooks and Redis state serialization for real-time parental intervention.  
4. **Phase 4: Expert Portal & Anonymization Pipeline** — Deploy PII redaction transformers and the web dashboard for parent-therapist collaboration.