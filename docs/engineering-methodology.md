# Engineering methodology

## From research to adoption

```mermaid
flowchart LR
    A["Problem & requirements"] --> B["Capability assessment"]
    B --> C["Architecture decision"]
    C --> D["Contract specification"]
    D --> E["Validation plan"]
    E --> F["Implementation or adoption"]
    F --> G["Evidence & review"]
    G --> B
```

| Stage | Deliverable |
| --- | --- |
| Discovery | Problem statement, constraints and success criteria |
| Research | Capability matrix, source notes and alternatives |
| Design | Responsibility boundaries, domain model and architecture decisions |
| Specification | Typed contracts, invariants, acceptance criteria and failure behavior |
| Adoption | Native, adapted or application-owned capability selection |
| Verification | Contract, integration and regression evidence |
| Review | Traceable decisions, limitations and remaining risks |

## Framework-native first

Prefer existing framework primitives when they satisfy the requirement. Adapt at integration boundaries when product semantics differ. Implement custom capabilities only when the application owns the concern or the framework cannot meet it.

Microsoft Agent Framework and n8n are complementary references for execution and declarative automation respectively. Evaluate capabilities against the selected versions before making implementation commitments.

## Spec-driven development

Define observable behavior and failure cases before implementation. Keep decisions traceable to requirements, contract versions and acceptance criteria. Review implementation evidence against the specification rather than treating completed tasks as proof of correctness.

## Quality and evidence

Distinguish deterministic software checks from probabilistic model evaluation. Contract tests verify schemas and policy invariants; evaluation scenarios assess model behavior, tool selection and task outcomes. Operational measurements require a defined environment and reproducible methodology.

Classify technical knowledge as reference material, proposed design, experimental evidence or verified implementation. Do not present hypothetical capabilities as deployed features.

## Public references

- [Microsoft Agent Framework](https://learn.microsoft.com/en-us/agent-framework/)
- [n8n documentation](https://docs.n8n.io/)
- [Model Context Protocol](https://modelcontextprotocol.io/)
- [Architecture Decision Records](https://adr.github.io/)

This repository records reusable engineering knowledge without reproducing proprietary implementation details.
