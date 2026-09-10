[🏠 Home](Home) | [🛠️ Skills](Agent-Skills) | [🔌 MCP](Model-Context-Protocol-MCP) | [📚 RAG](Retrieval-Augmented-Generation-RAG) | [🧠 Memory](Agent-Memory) | [🛡️ Security](Security-Implementation) | [📊 Summary](Comparison-Summary)


## 📚 Retrieval Augmented Generation (RAG)

**RAG** allows the agent to pull in relevant pieces of static knowledge from a large corpus of documents without needing to retrain the model.

### The Process
1. **Storage:** Humans upload manuals, dependency maps, and PDFs into a **Vector Database**.
2. **Retrieval:** The agent performs a **Semantic Search** (searching by meaning, not just keywords).
3. **Augmentation:** The matching "chunks" of text are inserted into the agent's context window.

### Use Case: The Dependency Map
If the agent is fixing a 500 error on the "Checkout Page," RAG retrieves the specific document: *`checkout-service-dependencies.md`*.

### Diagram: The RAG Pipeline
```mermaid
graph TD
    Doc[Company Manuals/Docs] --> Embed[Embedding Model]
    Embed --> VDB[(Vector Database)]
    
    User[Agent Query] --> Search[Semantic Search]
    VDB --> Search
    Search --> Context[Relevant Knowledge Chunks]
    Context --> LLM[AI Agent Context Window]
    LLM --> Answer[Informed Response]
