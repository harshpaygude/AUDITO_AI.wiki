## Overview

The SmartXchange system has four important actors. Each actor has a different responsibility.

## 1. Seller

The Seller has electronics stock and wants to sell it.

The Seller can:

- maintain products in a Price List
- set price per unit
- set available quantity
- set Minimum Order Quantity (MOQ)
- select stock condition
- create WTS (Want To Sell) offers
- set offer validity
- assign a Logistics Hub
- enable Smart Match
- view buyer bidding activity
- pause an offer
- see earnings and invoices

The Seller does not simply publish unverified stock. The offer first goes through Logistics verification.

## 2. Buyer

The Buyer wants to purchase electronics stock.

The Buyer can:

- browse live marketplace offers
- filter products by category, brand, model, specification and condition
- view price and quantity
- post a WTB (Want To Buy) request
- set a target price
- enable Smart Match
- set a Smart Match maximum price
- buy immediately
- make an offer / negotiate
- assign QC
- review QC results
- pay the Logistics Partner

## 3. Logistics Partner

The Logistics Partner is the physical operational layer.

The Logistics Partner:

- receives stock verification requests
- physically verifies stock
- confirms quantity and condition
- assigns work to hub team members
- receives QC assignments
- performs QC
- records approved and rejected quantity
- records rejection reasons
- collects buyer payment
- confirms payment in the platform
- manages dispatch and delivery updates
- settles seller payments
- settles platform commission
- collects security deposits

## 4. Admin / Relationship Manager

Admin oversees the platform.

During onboarding, Admin / Relationship Manager manually reviews the submitted company and owner information and documents.

After onboarding, a Relationship Manager can support the account and first trades.

## Simple role relationship

```text
SELLER
  │
  │ sells stock
  ↓
SMARTXCHANGE
  ↑
  │ buys stock
BUYER

LOGISTICS sits between the digital trade and physical stock:
- verification
- QC
- payment collection
- dispatch
- settlement

ADMIN oversees the platform.
```

## Important distinction

Seller and Buyer are the commercial participants.

Logistics is the physical verification and execution partner.

Admin is the platform control / oversight role.

## Source basis

- SmartXchange Platform Guide, pages 1–4.
- SmartXchange Onboarding Guide, pages 2–3.
