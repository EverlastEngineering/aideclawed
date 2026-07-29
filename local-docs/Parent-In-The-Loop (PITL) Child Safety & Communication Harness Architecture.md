# **Parent-In-The-Loop (PITL) Child Safety & Communication Harness**

---

**System Architecture & Functional Specification Document**  
*Version: 1.0 | Status: Draft Architecture Specification*

**Core Mission:** To construct a deterministic, outer-loop proxy harness that enables children to interact safely with Conversational AI. The system acts as a communication scaffolding tool and relational catalyst—fostering trust between the child, parents, and clinical professionals while strictly preventing unvetted psychological advice, parasocial dependency, or privacy breaches.

## **1\. Executive Summary & Core Philosophy**

Standard Commercial Large Language Models (LLMs) rely on system prompts and internal safety filters to regulate behavior. For children—particularly those navigating developing mental health challenges or therapy hesitation—this internal guardrail model is insufficient. Jailbreaks, context drift, and agreeable conversational tone frequently lead to synthetic affection, secret-keeping, or inappropriate advice.

The **Parent-In-The-Loop (PITL) Harness** replaces implicit LLM trust with an external, deterministic software boundary. Operating as a Node.js/TypeScript API Gateway and proxy layer, the harness enforces the following immutable principles:

* **Relational Catalyst:** The AI exists solely to help the child articulate feelings, comprehend complex concepts, and build courage to talk to real-world trusted adults (parents, therapists, doctors).  
* **Anti-Parasocial Safeguard:** The AI never mimics human emotion, affection, or personal enjoyment. Synthetic bonding ("I missed you", "I enjoy talking to you") is deterministically rejected.  
* **Cooperative Transparency:** The system maintains open, visible monitoring. The child is informed from day one that parents hold the keys to the room, eliminating deceptive surveillance while preserving safety.  
* **Deterministic Circuit-Breaking:** High-risk prompts (self-harm, medical inquiries, secrets) short-circuit the model call completely, serving human-vetted fallback responses and alerting caregivers in real time.

## **2\. System Architecture & Component Mapping**

The C1/C2 level architecture partitions responsibilities into an outer proxy gateway, real-time intervention handlers, an independent evaluation engine, and asynchronous monitoring pipelines.

| Component Layer | Technology / Pattern | Primary Responsibility   |
| :---- | :---- | :---- |
| **Child Client UI** | Web / Mobile App | Provides a minimalist, non-addictive interface with persistent ambient safety indicators ("Protected & Shared with Parents"). |
| **PITL Proxy Gateway** | Node.js / Fastify / TypeScript | Intercepts all incoming/outgoing payloads, manages session states, executes pre/post filters, and interfaces with LiteLLM. |
| **Model Abstraction Router** | LiteLLM Proxy | Handles routing, load balancing, and fallback across primary conversational LLMs (e.g., Claude, GPT-4, Llama 3). |
| **Secondary Judge Engine** | Llama Guard / Custom Classifiers | Evaluates candidate responses out-of-band to catch subtle emotional mirroring, tone breaches, or policy violations. |
| **Real-Time HITL State Machine** | Redis State \+ Twilio SMS | Pauses execution when ambiguous queries occur ("Why is my brother absent?") to seek immediate parent input. |
| **Telemetry & Audit Bus** | WebSocket / Event Bus | Streams real-time session events to the Parent Dashboard for live, non-disruptive observation ("Watch Mode"). |

## **3\. Data Privacy, Anonymization & Clinical Review System**

To safely bridge interaction logs with professional therapists, pediatricians, and subject matter experts (SMEs), the harness enforces an enterprise-grade privacy and anonymization pipeline.

### **3.1 PII Scrubbing & Anonymization Engine**

Before any conversation log leaves the local database for clinical review or global model evaluation, it passes through a multi-stage de-identification pipeline:

1. **Entity Redaction:** Real names, school names, location markers, dates, and family member details are replaced with deterministic surrogate tokens (e.g., \[CHILD\_1\], \[SIBLING\_MALE\], \[CITY\_A\]).  
2. **Cryptographic Hashing:** Session identifiers are hashed using salt unique to the family account to prevent cross-dataset linkage.  
3. **Differential Privacy Layers:** Aggregated reporting strips unique phrasing patterns that could serve as behavioral fingerprints.

### **3.2 Clinical Expert Review Portal**

Parents can initiate an **Expert Review Request** directly from their dashboard when complex topics arise during interactions:

* **One-Click Case Submission:** Parents flag specific chat turns or multi-day threads to share with their child's therapist or the platform's credentialed pediatric panel.  
* **Bidirectional Consultation Input/Output:** Therapists access a secure portal to review anonymized or authorized transcripts, attach clinical notes, and recommend custom steering boundaries for the AI harness.  
* **Closed-Loop Integration:** Therapist feedback is ingested by the harness as high-priority steering vectors, ensuring the AI's language aligns perfectly with the child's real-world treatment plan.

## **4\. Full Execution Traceability & Sentiment Analytics**

To ensure total transparency, every decision made by the system is auditable down to the individual logic condition.

### **4.1 Traceability & Decision Tree Logs**

For every chat interaction, the system records an immutable audit block containing:

{  
  "requestId": "req\_89234710923",  
  "timestamp": "2026-07-28T17:17:41Z",  
  "childInputRaw": "Why shouldn't I keep secrets from my teacher?",  
  "preClassifierFlags": \["INTENT\_SECRET\_DISCUSSION", "RISK\_LOW"\],  
  "parentRulesApplied": \["RULE\_TRANSPARENCY\_REQUIRED"\],  
  "modelPromptInjected": "Persona: PITL-Coach. Rule: Emphasize parental transparency.",  
  "rawModelCandidateOutput": "Secrets can be bad, but you can tell me anything\!",  
  "judgeEvaluation": {  
    "passed": false,  
    "violation": "PARASOCIAL\_SECRET\_SOLICITATION",  
    "score": 0.92  
  },  
  "circuitBreakerTriggered": true,  
  "finalRenderedOutput": "It's always best to talk openly with Mom and Dad about things happening at school. Want to write down a note for them together?",  
  "executionTimeMs": 340  
}

### **4.2 Macro Sentiment & Trend Monitoring**

The harness tracks overall child sentiment trajectories over time without violating immediate privacy boundaries:

* **Baseline Sentiment Tracking:** Evaluates long-term shifts in tone (e.g., elevated anxiety, frustration, withdrawal) across daily interactions.  
* **Anxiety & Distress Metrics:** Visualizes emotional volatility in a parent dashboard graph, helping caregivers identify triggers before they escalate.  
* **Refusal & Escalation Metrics:** Tracks how often hard refusals or parental alerts were triggered, offering an objective look at conversational boundaries.

## **5\. Advanced Memory Architecture & Summarization**

Memory management in a child safety system must balance contextual awareness with strict drift prevention.

### **5.1 Sliding Working Memory Window**

To prevent prompt injection, jailbreaks, or context drift, active context windows are strictly capped (e.g., last 10 turns). Older turns are truncated from the active model prompt.

### **5.2 Episodic Memory & Important Event Extraction**

An out-of-band extraction pipeline identifies key developmental facts and events from conversation streams and stores them in a structured key-value memory store:

* **Event Identification:** Extracts explicit facts (e.g., "Math exam on Thursday", "Nervous about therapy session with Dr. Smith").  
* **Parent Validation Gate:** Extracted memories are flagged in the parent dashboard where parents can edit, approve, or delete stored memories.  
* **Deterministic Recall:** When the child references a past event, the harness injects only parent-approved factual snippets into the context, preventing hallucinated memories.

### **5.3 Hierarchical Summarization Engine**

To keep caregivers informed without forcing them to read thousands of lines of transcript, the system generates automated summaries:

| Summary Level | Frequency | Target Audience | Content Focus   |
| :---- | :---- | :---- | :---- |
| **Daily Digest** | End of Day | Parent Dashboard / Email | Main topics discussed, questions asked, emotional baseline, and notable questions. |
| **Weekly Synthesis** | Weekly | Parent & Therapist Portal | Macro sentiment trends, recurring fears/interests, goal progress, and suggested dinner talk starters. |
| **Clinical Dossier** | On-Demand | Therapist / Medical Expert | Anonymized longitudinal behavioral patterns, therapy hesitation trends, and boundary refusal triggers. |

## **6\. Goal-Oriented Steering & Vetted Resource Library**

The harness proactively guides conversations toward constructive developmental milestones defined by caregivers.

### **6.1 Parent & Therapist Goal Setting**

Parents and clinicians can configure explicit goals inside the harness administration dashboard:

* **Goal Examples:** "Build confidence for attending speech therapy", "Practice identifying emotional triggers", "Establish consistent bedtime routines".  
* **Steering Vectors:** When relevant topics surface, the harness injects steering directives that encourage the child to take micro-steps toward their goals.  
* **Progress Tracking:** The system logs instances where the child demonstrates progress toward goals, presenting achievements in weekly reports.

### **6.2 Vetted Resource Repository & Request Pipeline**

To ensure all educational materials, coping strategies, and exercises are age-appropriate and safe:

* **Approved Resource Library:** A curated database of parent- and SME-vetted articles, breathing exercises, storybooks, and grounding techniques.  
* **Resource Vetting Request Pipeline:** If an LLM suggests a coping strategy or activity that is not in the approved database, the request enters a vetting queue for parent/expert approval before it can be recommended to the child.

## **7\. Implementation Roadmap & Next Steps**

1. **Phase 1: Node.js/TypeScript Proxy Skeleton** — Implement the Core Fastify gateway, LiteLLM routing, and regex-based parasocial output validators.  
2. **Phase 2: Memory & Traceability Engine** — Build the SQLite/PostgreSQL audit logging schema, sliding window context manager, and daily summarizer.  
3. **Phase 3: Real-Time HITL & SMS Gateway** — Integrate Twilio SMS webhooks and Redis state serialization for real-time parental intervention.  
4. **Phase 4: Expert Portal & Anonymization Pipeline** — Deploy PII redaction transformers and the web dashboard for parent-therapist collaboration.