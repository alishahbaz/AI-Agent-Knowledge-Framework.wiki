[🏠 Home](Home) | [🛠️ Skills](Agent-Skills) | [🔌 MCP](Model-Context-Protocol-MCP) | [📚 RAG](Retrieval-Augmented-Generation-RAG) | [🧠 Memory](Agent-Memory) | [🛡️ Security](Security-Implementation) | [📊 Summary](Comparison-Summary)


## 📊 Comparison Summary

Use this table to decide which knowledge implementation to use for your specific AI agent requirement.

| Requirement | Use This | Why? |
| :--- | :--- | :--- |
| **"Follow these 5 steps to reset a password"** | **Skills** | Repeatable, structured procedure. |
| **"What is the current CPU usage of Server A?"** | **MCP** | Requires real-time external system access. |
| **"What is the company policy on remote work?"** | **RAG** | Based on a written document/manual. |
| **"How did we fix this specific bug last month?"** | **Memory** | Based on past experience and outcomes. |

### Combined Workflow Example: The 500 Error
1. **Skill:** The agent triggers the `Triage Skill` $\rightarrow$ *Procedure: Check Logs.*
2. **MCP:** The agent uses `Log-MCP-Server` $\rightarrow$ *Action: Fetch error logs.*
3. **RAG:** The agent searches the `Architecture-Wiki` $\rightarrow$ *Knowledge: Find which service owns that log.*
4. **Memory:** The agent recalls $\rightarrow$ *Experience: "Last time this log appeared, the DB was throttled."*
5. **Resolution:** Agent suggests increasing DB capacity.
