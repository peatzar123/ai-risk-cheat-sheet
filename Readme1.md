# AI Risk Cheat Sheet: OWASP Top 10 for LLM (2025) × ISO/IEC 42001

A practical, side-by-side reference bridging **AI Security Engineering** and **AI Governance, Risk, and Compliance (GRC)**.  
This cheat sheet maps the **OWASP Top 10 for LLM Applications (2025)** to concrete attack scenarios, technical mitigations, and **ISO/IEC 42001:2023 (AIMS)** Annex A controls—explaining *why* each control matters from both an implementation and audit perspective.

## Who Is This For?
* **AI / Security Engineers:** Translate compliance requirements into concrete architectural guardrails.
* **GRC Consultants & Auditors:** Understand the technical mechanics behind AI risks and identify meaningful audit evidence.

---

## Risk Mapping Matrix

| OWASP Risk (2025) | Real-World Attack Scenario | Technical & Architectural Mitigations | ISO/IEC 42001:2023 Mapping & Rationale |
| :--- | :--- | :--- | :--- |
| **LLM01:2025**<br>**Prompt Injection** | **Indirect Injection in RAG:** An attacker embeds hidden instructions (e.g., white text on a white background) inside a public PDF or resume. When an enterprise RAG assistant retrieves and summarizes the file, the hidden prompt hijacks the LLM to exfiltrate internal context via a rendered Markdown image link or invoke unauthorized tools. | • **Privilege Separation:** Strictly separate system instructions from untrusted user/retrieved data (e.g., structured delimiters, instruction hierarchy).<br>• **Least-Privilege Tooling:** Restrict function/tool permissions and require Human-in-the-Loop (HITL) approval for state-changing actions.<br>• **Input/Output Guardrails:** Deploy secondary classifiers to detect injection patterns and sanitize rendered outputs (e.g., strip external image links). | • **A.6.2.4 (Verification & Validation):** Requires pre-deployment adversarial testing and red-teaming against direct/indirect injection payloads to prove model robustness.<br>• **A.6.2.6 (Operation & Monitoring):** Mandates continuous runtime monitoring of prompts, outputs, and anomalous tool invocations to detect live hijacking attempts.<br>• **A.9.4 (Intended Use):** Enforces operational boundaries so injected commands cannot push the AI system outside its authorized scope. |
| **LLM02:2025**<br>**Sensitive Information Disclosure** | **Cross-Tenant / RAG Data Leakage:** A corporate chatbot indexes internal SharePoint documents into a shared vector database without enforcing document-level permissions. A junior employee asks about executive compensation and the LLM retrieves and summarizes a restricted HR file. *(Also occurs when PII or secrets memorized during fine-tuning are extracted via targeted prompting.)* | • **Permission-Aware Retrieval:** Enforce document-level RBAC/ABAC metadata filtering *before* vector search results reach the LLM.<br>• **Data Sanitization & DLP:** Run automated PII/secret redaction during ingestion, fine-tuning prep, and output generation.<br>• **Data Minimization:** Exclude unnecessary sensitive attributes from training sets and apply differential privacy where feasible. | • **A.7.4 (Data Quality) & A.7.6 (Data Preparation):** Requires classifying, scrubbing, and sanitizing PII or confidential data *prior* to training, fine-tuning, or vector indexing.<br>• **A.6.2.6 (Operation & Monitoring):** Supports runtime Data Loss Prevention (DLP) guardrails to catch and block sensitive disclosures in production.<br>• **A.6.2.8 (Recording of Event Logs):** Ensures user queries and system responses are logged for incident investigation and auditability—while protecting logs from over-retaining raw sensitive data. |
| **LLM03:2025**<br>**Supply Chain** | 🚧 *In Progress* | 🚧 *In Progress* | 🚧 *In Progress* |
| **LLM04:2025**<br>**Data and Model Poisoning** | 🚧 *In Progress* | 🚧 *In Progress* | 🚧 *In Progress* |
| **LLM05:2025**<br>**Improper Output Handling** | 🚧 *In Progress* | 🚧 *In Progress* | 🚧 *In Progress* |
| **LLM06:2025**<br>**Excessive Agency** | 🚧 *In Progress* | 🚧 *In Progress* | 🚧 *In Progress* |
| **LLM07:2025**<br>**System Prompt Leakage** | 🚧 *In Progress* | 🚧 *In Progress* | 🚧 *In Progress* |
| **LLM08:2025**<br>**Vector and Embedding Weaknesses** | 🚧 *In Progress* | 🚧 *In Progress* | 🚧 *In Progress* |
| **LLM09:2025**<br>**Misinformation** | 🚧 *In Progress* | 🚧 *In Progress* | 🚧 *In Progress* |
| **LLM10:2025**<br>**Unbounded Consumption** | 🚧 *In Progress* | 🚧 *In Progress* | 🚧 *In Progress* |

---

## References
* [OWASP Top 10 for LLM & Generative AI Applications (2025)](https://genai.owasp.org/llm-top-10/)
* [ISO/IEC 42001:2023 — Information technology — Artificial intelligence — Management system](https://www.iso.org/standard/81230.html)
