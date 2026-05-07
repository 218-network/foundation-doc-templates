# Document Review Flow

## Purpose

This graph defines the required path from template to public document.

## Mermaid Diagram

```mermaid
flowchart LR
    template["Template<br/>scaffolded"]:::public
    draft["Repo-specific draft"]:::workflow
    boundary["Boundary and claim review"]:::workflow
    publish["Public document<br/>published"]:::public
    release["Released artifact doc<br/>released after evidence"]:::release

    template --> draft --> boundary --> publish --> release

    classDef foundation fill:#e8f5ee,stroke:#2b6b4d,color:#123526
    classDef public fill:#fff7df,stroke:#9a6a12,color:#332100
    classDef private fill:#f4e9ff,stroke:#70479c,color:#2f1749
    classDef sealed fill:#ffe8e8,stroke:#a33a3a,color:#4a1111
    classDef release fill:#e8f7ff,stroke:#277491,color:#12323e
    classDef workflow fill:#eef0f3,stroke:#58606b,color:#20242a
```

## Interpretation Notes

- Public docs can be published without artifact release.
- Released artifact docs require evidence.

## Boundary Notes

- Private source material stays excluded.
- Public examples stay synthetic unless approved.

## Follow-Up Actions

- Add review checklists to receiving repos.
- Keep status tables visible.
