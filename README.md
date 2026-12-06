# Enterprise CRM System — Engineering Reflection

As a Full-Stack Engineer at Shanghai Fanci, I worked on the company’s internal CRM for client, contract and finance operations. The company keeps the commercial system’s source code private. This reflection covers how I handled recurring charges and payment corrections, and how I made reconciliation changes reviewable before they were applied.

[Engineering tickets](TICKETS.md)

## My Contributions

- Built customer-list and portfolio-summary views, including service-manager lookup. Worked on onboarding, including customer source details and recurring charges.
- Implemented customer-linked contract records and worked on validated churn registration and history.
- Updated finance flows across customer records, receivables, payment history, expenses and collection tasks. Added reconciliation logic to bring the workflow back into agreement with the recorded payments.
- Added a preview and apply path for scoped status reconciliation. When an earlier payment was corrected, I also checked whether its generated renewal bill could be removed without losing an existing receipt.
- Clarified the user-facing label for the charge amount so it described the payment period. Investigated a date calculation error in first-cycle creation and added input validation around the failing path.

## Overview

Shanghai Fanci used an internal CRM to manage clients, contracts, financial records and document archives. I worked across the customer and finance workflows, including the relationship between recurring service charges, posted payments and collection work.

## Business Challenge

Finance staff needed to know the amount due for each service period, what had already been paid and which items still needed action. One recurring charge field was easy to read as a total contract value. A value entered under that interpretation could affect each generated receivable and make the customer record disagree with reporting and collections.

## Tech Stack

Next.js, React, TypeScript and Supabase Auth, PostgreSQL and Storage. Application roles govern staff workflows. The scope of database row-level security for the workflows described here is pending confirmation.

## System Architecture

```mermaid
flowchart LR
    S[Staff] --> C[CRM workflows] --> A[Authenticated application APIs]
    A --> P[Supabase records and attachments]
    P --> R[Receivables and payment reconciliation]
    R --> T[Finance reporting and collection tasks]
```

## Engineering Decisions

I made the period amount explicit at the point of entry and used a shared status calculation for finance workflows. Status depended on the amount payable, what had been paid and whether the period was overdue. This gave list views and reconciliation routines a common rule to follow. Decisions about service periods and payment status stayed in application logic, where they could be applied consistently across customer and finance screens.

The CRM stayed on Supabase during hosting changes. The member website and its file delivery portal retained their own accounts and data model, so changing where the web apps ran did not require moving CRM identities and attachments at the same time.

## Technical Challenges

One first-payment scenario could fail when the first cycle end became an invalid date. The fix corrected the date calculation and validated the inputs before serialising the result. Another challenge was that recording a payment could affect several views at once. Reconciliation needed to account for unpaid, partial, paid and overdue periods consistently across payment history and collection work.

## Outcomes

**Delivered.** Staff could trace a customer or contract to receivables, recorded payments and outstanding amounts for follow-up. Reconciliation supported a customer- or invoice-scoped preview before applying changes.

**Evidence.** The finance reliability changes are recorded in source history. Before-and-after reconciliation time and error rates are unavailable.

## Reflection

- **Agree on a worked ledger with finance.** I would use a month-end contract to walk through the first cycle, a partial payment, an overdue balance and a correction to an earlier payment. Finance could confirm the expected balance, next invoice and collection status at each step, and those examples could drive both UI checks and automated tests.
- **Link each preview to what was applied.** I would record its scope, input versions and resulting changes, and ask the operator to recompute if a new payment appeared in the meantime. That would make downstream changes explainable and avoid applying a stale preview.
