# Project Plan: The Stygian Oracle

**Project Type:** Multi-Agent Narrative Assistant (RAG + Generative)
**Context:** Google x Kaggle Agents Intensive Capstone Project
**Target Framework:** Google Agent Engine / Vertex AI
**Deadline:** December 1, 2025
**Status:** **ACTIVE**

---

## 1. Executive Summary
The **Stygian Oracle** is an AI-driven "Seneschal" designed to assist a Game Master (Storyteller) in running a *World of Darkness* tabletop RPG. Unlike standard wikis, the Oracle utilizes a multi-agent architecture to distinguish between **factual lore retrieval** (RAG) and **narrative extrapolation** (Generative AI).

The system leverages existing campaign notes stored in **TrilliumNext**, utilizing the ETAPI to ingest structured data into a **Pinecone** vector store. The reasoning layer is powered by **Google Agent Engine**, adhering to the Capstone requirements for native Google tool usage.

---

## 2. System Architecture

### High-Level Data Flow
1.  **Source:** TrilliumNext Server (Self-Hosted) via ETAPI.
2.  **Ingestion Pipeline:** Python ETL $\rightarrow$ Text Cleaning/Chunking $\rightarrow$ Vertex AI Embeddings $\rightarrow$ Pinecone.
3.  **Reasoning Engine:** Google Agent Engine (Router Pattern).
4.  **User Interface:** Streamlit or Console (MVP) connecting to Agent Engine API.

### Tech Stack
* **Language:** Python 3.11+
* **LLM/Embeddings:** Gemini Pro / Vertex AI Embeddings
* **Vector Database:** Pinecone
* **Agent Framework:** Google Agent Engine
* **Data Source:** TrilliumNext ETAPI

---

## 3. Component Specifications

### Component A: The Ingestion Pipeline ("The Archivist")
* **Objective:** Replicate the hierarchical context of Trillium notes into flat vector metadata.
* **Extraction Logic:**
    * Traverse the Trillium tree starting from a root Campaign ID.
    * Extract Note Body (HTML/Markdown) and convert to plain text.
    * **Critical:** Parse Trillium Attributes (promoted attributes) to map to vector metadata.
* **Chunking Strategy:**
    * Recursive Character Text Splitter (overlap: 100 chars).
    * Respect Markdown headers to keep semantic sections together.
* **Metadata Schema:**
    ```json
    {
      "note_id": "trillium_uuid",
      "title": "Note Title",
      "path": "/Campaign/City/Sector/Location",
      "tags": ["#npc", "#brujah", "#camarilla"],
      "attributes": {
        "status": "alive",
        "generation": "8"
      }
    }
    ```

### Component B: The Agentic Mind ("The Orchestrator")
* **Platform:** Google Agent Engine.
* **Pattern:** Router/Worker.
* **Agent Persona:** "The Seneschal" – Efficient, loyal, cynical, steeped in *World of Darkness* lore.
* **Tool Definitions:**
    1.  `lookup_lore(query: str, filter_tags: list)`: Searches Pinecone. Returns factual context + source path.
    2.  `roll_dice(pool: int, difficulty: int)`: Simulates d10 dice mechanics.
    3.  `extrapolate_consequence(action: str, context: str)`: Generative tool for "What happens next?" scenarios.

### Component C: Narrative Control ("The Dungeon Master")
* **Tone Enforcement:**
    * System prompts must enforce a "Gothic-Punk/Noir" aesthetic.
    * Avoid "helpful AI" cheerfulness; prefer brevity and atmosphere.
* **Safety/Constraints:**
    * Agent must distinguish between "Canon" (Vector Retrieval) and "Speculation" (LLM Gen).

---

## 4. Execution Roadmap (The Sprint)

### Phase 1: Data Foundation (Nov 20 - Nov 22)
* [ ] **Nov 20:** Develop Python script for Trillium ETAPI authentication and tree traversal.
* [ ] **Nov 21:** Implement attribute extraction logic and Pinecone upsertion.
* [ ] **Nov 22:** Verification: Query the vector store to ensure metadata filters work correctly.

### Phase 2: The Brain (Nov 23 - Nov 26)
* [ ] **Nov 23:** Initialize Google Agent Engine project. Define Agent Manifest.
* [ ] **Nov 24:** Implement the `lookup_lore` tool function connecting Agent Engine to Pinecone.
* [ ] **Nov 25:** Implement "Personality" prompting and `extrapolate_consequence` tool.
* [ ] **Nov 26:** End-to-end testing (Input $\rightarrow$ Agent $\rightarrow$ Tool $\rightarrow$ Output).

### Phase 3: Polish & Pitch (Nov 27 - Nov 29)
* [ ] **Nov 27:** Refine response latency and tone.
* [ ] **Nov 28:** **CODE FREEZE**. Dry run of the demo scenario.
* [ ] **Nov 29:** Record 3-minute pitch video (Screen capture of interaction + Voiceover).

### Phase 4: Delivery (Nov 30 - Dec 01)
* [ ] **Nov 30:** Video editing and Final Write-up.
* [ ] **Dec 01:** Kaggle Submission.

---

## 5. Risk Assessment

| Risk | Probability | Mitigation Strategy |
| :--- | :--- | :--- |
| **Trillium API Latency/Rate Limits** | Low | Local server environment; script will handle retries/backoff gracefully. |
| **Agent Engine Learning Curve** | Medium | Fallback: If Agent Engine configuration stalls, revert to LangChain on Vertex AI (Standard RAG). |
| **Video Production Delays** | Medium | Adhere strictly to Code Freeze on Nov 28. The tech doesn't need to be perfect; the story does. |