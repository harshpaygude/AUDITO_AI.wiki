# SmartXchange Documentation Generator

This script creates all Markdown documentation files and folders referenced in `sidebars.ts` for the SmartXchange Docusaurus wiki.

## Python Script

```python
from pathlib import Path

DOCS_DIR = Path("docs")

documents = {
    "overview": [
        "welcome",
        "how-to-use",
        "evidence-confidence",
    ],
    "business-stakeholders": [
        "business-context",
        "actors-responsibilities",
        "onboarding-trust",
        "seller-journey",
        "buyer-journey",
        "admin-rm",
        "logistics-partner",
    ],
    "business-workflows": [
        "trade-lifecycle",
        "offer-listing-states",
        "matching-deal-purchase",
        "moq-negotiation",
        "qc-workflow",
        "payment-stock-release-delivery",
        "settlement-commission",
        "exceptions-document-expiry",
    ],
    "system-design": [
        "architecture-overview",
        "actor-service-map",
        "service-interconnections",
        "data-model-entity-relationships",
        "service-interaction-matrix",
        "current-vs-proposed-architecture",
    ],
    "sequence-diagrams-flow-maps": [
        "master-e2e-sequence",
        "onboarding-sequence",
        "trade-sequence",
        "qc-payment-stock-release-sequence",
        "actor-flows",
        "document-expiry-flow",
    ],
    "additional-feature-rnd": [
        "additional-rnd-overview",
        "whatsapp-notifications",
        "seller-buyer-scoring",
        "moq-negotiation-enhancements",
        "before-vs-after",
        "proposed-features-validation",
    ],
    "finance-logistics-qc": [
        "financial-documents-events",
        "qc-stock-verification",
        "logistics-delivery",
        "payment-confirmation-release",
        "settlement-commission-finance",
    ],
    "security-risks-open-questions": [
        "identity-access-boundaries",
        "security-considerations",
        "edge-cases-failure-paths",
        "risks-dependencies",
        "client-validation-questions",
    ],
}


def title_from_slug(slug):
    return slug.replace("-", " ").title()


created = 0
skipped = 0

for folder, slugs in documents.items():
    directory = DOCS_DIR / folder
    directory.mkdir(parents=True, exist_ok=True)

    for slug in slugs:
        file_path = directory / f"{slug}.md"

        if file_path.exists():
            print(f"SKIPPED (already exists): {file_path}")
            skipped += 1
            continue

        title = title_from_slug(slug)

        content = f"""---
title: {title}
---

# {title}

## Overview

Document the purpose, scope, and business or technical context of {title.lower()}.

## Key Details

- Describe the main concepts and requirements.
- Identify the relevant stakeholders, services, or workflows.
- Explain the expected system behaviour.

## Workflow or Implementation

Document the relevant steps, dependencies, validations, and outcomes.

## Exceptions and Risks

Describe applicable failure scenarios, edge cases, and recovery procedures.

## Open Questions

- Record unresolved requirements and decisions.
"""

        file_path.write_text(content, encoding="utf-8")
        print(f"CREATED: {file_path}")
        created += 1

print("\nGeneration complete.")
print(f"Created: {created}")
print(f"Skipped existing files: {skipped}")
print(f"Total configured documents: {created + skipped}")
```

## Execution

Save the Python code above as `create_docs.py` in the SmartXchange project root, then run:

```bash
cd ~/smartxchange-wiki
python3 create_docs.py
npm run start
```

**Note:** The script creates missing Markdown files without overwriting existing files. The generated content is a starter template; replace it with the actual documentation for each topic.