# LLM Zoomcamp 2026 — Module 3: AI Orchestration with Kestra

This repository contains the code, flows, and solutions for the **Module 3: AI Orchestration with Kestra** homework. 

---

## 🛠️ Setup and Installation

Follow 03-setup.md to set Kestra up and load the flows.

---

## 📝 Homework Questions & Solutions

### Question 1: Context Engineering
**Question:** After trying the same prompt in ChatGPT vs Kestra's AI Copilot, what is the primary reason AI Copilot generates better Kestra flows?

* **Answer:** **AI Copilot has access to current Kestra plugin documentation**
* **Explanation:** Kestra's AI Copilot is built using context engineering (RAG) which grounds the system with up-to-date documentation on Kestra's core components and plugin syntax, preventing hallucinations that general-purpose models experience due to training cutoff dates or lack of niche dataset exposure.

---

### Question 2: RAG vs No RAG
**Question:** Run both `1_chat_without_rag.yaml` and `2_chat_with_rag.yaml` in the Kestra UI. Read the execution logs for each. The non-RAG response about Kestra 1.1 features is best described as:

* **Answer:** **Vague, generic, or fabricated — the model guesses from training data**
* **Explanation:** Without RAG, the LLM hallucinates or gives a generic response. When RAG is active (ingesting the raw release notes), the model retrieves the exact markdown content and summarizes the actual feature updates accurately.

---

### Question 3: Token usage — short summary
**Question:** Run `4_simple_agent.yaml` with `summary_length = short` (leave the other inputs as defaults). Open the execution logs and find the token usage logged by the `log_token_usage` task. What is the approximate **output** token count for `multilingual_agent`?

* **Answer:** **60-100 tokens**
* **Explanation:** When requesting a `short` summary, the system prompt restricts output to 1-2 sentences. The Gemini 2.5 Flash model produces a concise summary requiring roughly **60-100 output tokens**.

---

### Question 4: Token usage — long summary
**Question:** Run `4_simple_agent.yaml` again with `summary_length = long`. Compare the `multilingual_agent` output token count to your result from Question 3. Roughly how many times more output tokens does the long summary use?

* **Answer:** **2-5x more**
* **Explanation:** A `long` summary instructs the model to write 1-3 paragraphs. The output token size typically increases from ~60-100 tokens to ~200-350 tokens, which is **2-5x more** tokens than the short summary.

---

### Question 5: Modifying a flow
**Question:** Open `4_simple_agent.yaml` in the Kestra flow editor. Find the `english_brevity` task and change its prompt from asking for exactly **1 sentence** to asking for exactly **3 sentences**. Save the flow, then run it with `summary_length = long`. Compare the `english_brevity` output token count to the original 1-sentence version (also with `summary_length = long`). How do they compare?

* **Answer:** **2-4x more**
* **Explanation:** Changing the constraint from a single sentence to exactly three sentences expands the output length proportionally. The token output for three sentences is approximately **2-4x more** than a single sentence.

---

### Question 6: Best Practices
**Question:** Based on what you learned in this module, for production workflows requiring deterministic, repeatable results with strict compliance requirements (e.g., financial reporting, workflows in highly regulated industries), which approach is most appropriate?

* **Answer:** **Use traditional task-based workflows for predictability and auditability**
* **Explanation:** While generative AI and agents provide excellent reasoning and flexibility, they lack absolute determinism. In strictly regulated industries or financial pipelines, every state change, transaction, and data transformation must be predictable, auditable, and repeatable. Traditional workflows (e.g., task-based flows) enforce these constraints perfectly.
