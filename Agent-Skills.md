[🏠 Home](Home) | [🛠️ Skills](Agent-Skills) | [🔌 MCP](Model-Context-Protocol-MCP) | [📚 RAG](Retrieval-Augmented-Generation-RAG) | [🧠 Memory](Agent-Memory) | [🛡️ Security](Security-Implementation) | [📊 Summary](Comparison-Summary)

## 🛠️ Agent Skills

An **Agent Skill** is a predefined set of instructions (and sometimes code) that tells an agent *how* to perform a specific task.

### How it Works: Progressive Disclosure
The agent does not load every skill at once. Instead, it uses **Progressive Disclosure**: it only pulls in the "Triage Skill" when it detects a system error.

### Example: The Triage Skill
For a 500 Internal Server Error, a Triage Skill provides:
1. **The Procedure:** 
   - Step 1: Check the error rate.
   - Step 2: Check recent deployment timestamps.
2. **The Judgment:** 
   - "If error rates are > 10% and a deployment happened in the last 30 mins, suggest a rollback."
   - "If the cause is unknown after 3 steps, **escalate to a human engineer.**"

### Diagram: Skill Execution Flow
```mermaid
sequenceDiagram
    participant Agent
    participant Skill_Library as Skill Library
    participant System as Production System

    Agent->>Skill_Library: Detects 500 Error $\rightarrow$ Request "Triage Skill"
    Skill_Library-->>Agent: Sends Procedure + Judgment
    Agent->>System: Executes Step 1 (Check Error Rate)
    System-->>Agent: Returns 15% Error Rate
    Agent->>Agent: Applies Judgment (Trigger Rollback Suggestion)