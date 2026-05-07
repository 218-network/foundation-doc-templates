# Template System Map

## Purpose

This graph maps doc templates to receiving public repositories.

## Mermaid Diagram

```mermaid
flowchart LR
    templates["foundation-doc-templates<br/>published / scaffolded"]:::public
    receiving["Receiving Foundation repos"]:::foundation
    review["Repo owner review"]:::workflow
    publicDocs["Public docs<br/>published or scaffolded"]:::public

    templates --> receiving --> review --> publicDocs

    classDef foundation fill:#e8f5ee,stroke:#2b6b4d,color:#123526
    classDef public fill:#fff7df,stroke:#9a6a12,color:#332100
    classDef private fill:#f4e9ff,stroke:#70479c,color:#2f1749
    classDef sealed fill:#ffe8e8,stroke:#a33a3a,color:#4a1111
    classDef release fill:#e8f7ff,stroke:#277491,color:#12323e
    classDef workflow fill:#eef0f3,stroke:#58606b,color:#20242a
```

## Interpretation Notes

- Templates reduce repeated boundary work but do not decide authority.
- Receiving repos must add their own status and review gates.

## Boundary Notes

- Templates cannot carry private data or become final claims without review.
- Copying a template does not release an artifact.

## Follow-Up Actions

- Keep templates aligned with status-language standard.
- Review template drift after each new repo batch.
