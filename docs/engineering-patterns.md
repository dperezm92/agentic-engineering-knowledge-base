# Engineering patterns

A compact pattern catalog for enterprise agentic systems. Each pattern identifies a problem, a design response and a boundary.

| Pattern | Problem | Design response |
| --- | --- | --- |
| Specialized agent | A general-purpose agent has unclear responsibilities | Define a role, expected outcome, permitted tools and escalation rules |
| Structured decision | Free-form model output cannot safely drive business routing | Validate a typed outcome before applying explicit transition rules |
| Governed tool | Model-generated arguments can trigger unauthorized operations | Validate schema, identity, scope and policy independently of the model |
| Context assembly | Conversation history grows or contains irrelevant material | Select relevant instructions, state, authorized knowledge and tool results within a budget |
| Versioned publication | Editable configuration changes during execution | Seal a validated, versioned artifact before starting a session |
| Capability catalog | New operations require changes throughout the system | Describe supported operations, schemas and ports through reusable contracts |
| Human approval | An uncertain or consequential decision needs oversight | Define an authorized review boundary and explicit continuation semantics |
| Idempotent operation | Retried or resumed processing can duplicate side effects | Associate operations with stable identities and enforce deduplication at the business boundary |

## Context and knowledge engineering

```mermaid
flowchart LR
    A["Authorized knowledge sources"] --> B["Retrieval and relevance"]
    C["Agent instructions"] --> D["Context assembly"]
    E["Session state"] --> D
    B --> D
    F["Tool results"] --> D
    D --> G["Model invocation"]
    G --> H["Validated outcome"]
```

Treat retrieved material and tool output as untrusted data. Preserve source provenance, access scope and relevance. Distinguish conversational memory from authoritative business records.

A technical knowledge base can organize components, contracts, dependencies and architecture decisions as linked concepts. Graph-based navigation and retrieval are complementary patterns; neither implies that a particular retrieval system has been implemented.

## Automation boundaries

An agent may interpret a request and propose an operation. The workflow controls transitions, the application authorizes actions, and the business service owns its state changes. Use asynchronous messaging and durable execution only where workload requirements justify them.

These patterns are design guidance, not claims of implementation or production performance.
