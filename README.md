# Agentic Engineering Knowledge Base

**Engineering patterns for designing, integrating and governing AI-powered software systems.**

![Engineering](https://img.shields.io/badge/Engineering-Knowledge%20Base-334155?style=flat-square)
![Agentic AI](https://img.shields.io/badge/AI-Agentic%20Systems-0F766E?style=flat-square)
![Architecture](https://img.shields.io/badge/Architecture-Design%20Patterns-2563EB?style=flat-square)
![Documentation](https://img.shields.io/badge/Approach-Documentation%20First-475569?style=flat-square)

## Overview

A curated collection of engineering principles, architectural patterns and adoption practices for intelligent enterprise applications.

The focus is on translating technical research and practical software engineering experience into reusable design knowledge: agent configuration, context management, declarative automation, workflow governance, integration boundaries and software quality.

This is a documentation-only portfolio. It presents generalized patterns and design recommendations, not proprietary implementations, executable applications or measured production results.

## Engineering knowledge map

```mermaid
flowchart TD
    A["Business requirements"] --> B["Domain and capability modeling"]
    B --> C["Agent roles and operation contracts"]
    B --> D["Declarative workflow definitions"]
    C --> E["Context and tool engineering"]
    D --> F["Validation and publication"]
    E --> G["Framework-native execution"]
    F --> G
    G --> H["Business integrations and outcomes"]
    G --> I["Evaluation and observability"]
    H --> J["Engineering feedback"]
    I --> J
    J --> B
```

## Knowledge areas

| Area | Engineering focus |
| --- | --- |
| Agent design | Specialized roles, responsibilities, instructions and permitted capabilities. |
| Context engineering | Relevant instructions, conversation state, retrieved knowledge and tool results. |
| Declarative systems | Versioned configuration, capability descriptors, typed contracts and schema-driven authoring. |
| Workflow engineering | Explicit transitions, structured decisions, publication and execution boundaries. |
| Intelligent automation | Business operations, events, approvals and controlled external side effects. |
| Knowledge engineering | Source provenance, dependency relationships, retrieval and architecture decision records. |
| AI governance | Authorization, validation, tenant isolation and auditable outcomes. |
| Software quality | Contract tests, regression, model evaluation and operational diagnostics. |

## Core principles

- **Domain first:** define responsibilities and business outcomes before selecting an agent framework.
- **Context by design:** select relevant, authorized information rather than indiscriminately adding history.
- **Declarative where useful:** separate configurable intent from implementation mechanics.
- **Framework-native first:** adopt native capabilities, adapt at boundaries and justify custom extensions.
- **Explicit authority:** models propose; trusted application policies authorize consequential actions.
- **Evidence-based engineering:** distinguish verified behavior, design decisions and hypotheses.

## Technology adoption

Microsoft Agent Framework (MAF) provides an execution-oriented reference for agents and workflows. n8n provides a complementary reference for configurable automation and workflow authoring. MCP supports standardized integration with external tools and resources.

Frameworks are evaluated against domain requirements, supported contracts, security boundaries and operational constraints rather than selected solely by popularity.

## Documentation

| Document | Contents |
| --- | --- |
| [Engineering patterns](docs/engineering-patterns.md) | Reusable patterns for agents, context, knowledge and automation. |
| [Engineering methodology](docs/engineering-methodology.md) | Spec-driven development, architecture evaluation, adoption decisions and evidence. |

## Related portfolio studies

These public, documentation-only studies explore complementary architectural concerns.

- [Agentic Workflow Architecture](https://github.com/dperezm92/agentic-workflow-architecture)
- [AI Gateway Reference](https://github.com/dperezm92/ai-gateway-reference)
- [Visual Workflow Authoring](https://github.com/dperezm92/visual-workflow-authoring)
- [Microsoft Agent Framework Lab](https://github.com/dperezm92/microsoft-agent-framework-lab)
- [Multi-Tenant Reference Architecture](https://github.com/dperezm92/multi-tenant-reference-architecture)

---

*Software Engineering · Applied AI · Context Engineering · Technical Research · Architecture Adoption*
