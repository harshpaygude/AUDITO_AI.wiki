# 01 — Trade Sequence Diagram

## My step-by-step understanding

```mermaid
sequenceDiagram
    participant S as Seller
    participant P as SmartXchange
    participant L as Logistics
    participant B as Buyer

    S->>P: Create WTS offer
    P->>L: Send stock verification request
    L->>L: Physically inspect stock
    L->>P: Submit verified quantity/condition
    P->>P: Approve offer / make Live

    B->>P: Browse marketplace
    B->>P: Instant Buy or Make Offer
    P->>S: Deal information / buyer interest through platform
    P->>P: Confirm deal
    P->>B: Proforma Invoice
    P->>S: Deal / invoice visibility

    B->>P: Assign QC
    P->>L: QC request
    L->>L: Inspect stock
    L->>P: QC result + rejection reasons
    P->>P: Generate Final Invoice for approved quantity

    B->>L: Pay by cash / bank transfer
    L->>P: Mark Payment Confirmed
    P->>P: Release stock
    L->>L: Dispatch goods
    L->>P: Update dispatch / delivery
    P->>B: Order status / completion

    L->>S: Settle seller amount
    L->>P: Settle platform commission
```

## Key understanding

The platform is the shared system of record and workflow coordinator, while the physical inspection, payment collection and dispatch actions happen through the Logistics Partner.

## Identity model

Buyer and seller do not directly see each other's real identity; communication is mediated by the platform.
