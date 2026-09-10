---
[🏠 Home](Home) | [🛠️ Skills](Agent-Skills) | [🔌 MCP](Model-Context-Protocol-MCP) | [📚 RAG](Retrieval-Augmented-Generation-RAG) | [🧠 Memory](Agent-Memory) | [🛡️ Security](Security-Implementation) | [📊 Summary](Comparison-Summary)
---

## 🧠 Agent Memory

**Memory** is different from RAG. While RAG is knowledge provided by *humans*, Memory is knowledge acquired by the *agent* through experience.

### The Feedback Loop
1. **Interaction:** The agent struggles to fix an error but eventually finds the solution.
2. **Storage:** The agent writes the solution back to its own memory store.
3. **Recall:** The next time a similar error occurs, the agent recalls: *"Last time this happened, the issue was actually a hidden timeout in the legacy auth-service, not the runbook's suggestion."*

### RAG vs. Memory
| Feature | RAG | Memory |
| :--- | :--- | :--- |
| **Source** | Curated Docs (Human) | Experience (Agent) |
| **Storage** | Vector DB | Long-term Memory Store |
| **Nature** | Static/Official | Dynamic/Empirical |

### Diagram: Memory Cycle
```mermaid
graph LR
    Problem[New Error] --> Action[Agent Tries Fixes]
    Action --> Success[Fix Found]
    Success --> Write[Write to Memory]
    Write --> Store[(Agent Memory)]
    Store --> Recall[Recall for Future Error]
    Recall --> Problem
