# Enterprise CRM System — Engineering Reflection

As a Full-Stack Engineer at Shanghai Fanci, I worked on the company’s internal CRM for client, contract and finance operations. The company keeps the commercial system’s source code private. This reflection covers how I handled recurring charges and payment corrections, and how I made reconciliation changes reviewable before they were applied.

[Engineering work log](TICKETS.md) — [CRM-03](TICKETS.md#crm-03), [CRM-04](TICKETS.md#crm-04), [CRM-05](TICKETS.md#crm-05), [CRM-13](TICKETS.md#crm-13), [CRM-14](TICKETS.md#crm-14).

## My role

I implemented customer and contract workflows, portfolio views and validated churn registration. My finance work included shared receivable-state calculation, payment-history corrections, reconciliation preview and apply, and guarded handling of automatically generated next-cycle bills.

**Stack:** Next.js, React, TypeScript, Supabase Auth, PostgreSQL and Storage.

## The business model

```mermaid
flowchart TD
    C[Customer and contract] --> P[Billing periods]
    P --> S[Shared balance and status rule]
    R[Recorded payments] --> S
    S --> V[Scoped preview shows differences]
    V --> A{Operator confirms apply?}
    A -->|Yes| T[Update receivable status and collection tasks]
    A -->|No| Z[Keep existing records]
    R --> RC[Qualifying payment correction]
    RC --> N{Related auto-generated next bill?}
    N -->|No| Z
    N -->|Yes| E{Payment or linked receipt?}
    E -->|Yes| H[Preserve and flag]
    E -->|No and eligible| X[Remove unpaid generated bill and its tasks]
```

## Decisions and trade-offs

### 1. Make finance state follow a shared rule

The period amount was easy to interpret as a total contract value. I clarified the input at onboarding and corrected a date-calculation failure so invalid dates would be rejected before serialisation.

Across finance screens I introduced a shared calculation based on the period amount, recorded payments and due date. Paid or overpaid items display no remaining balance. This avoids customer views and collection workflows using inconsistent definitions of settlement.

A shared function is not enough if stored or dependent records have already drifted. The system still needs a way to identify and correct stale state. This is why I added reconciliation rather than assuming every existing record would be correct after updating the calculation.

### 2. Preview before applying changes

The reconciliation endpoint supports a customer- or invoice-scoped preview and a separate application of the correction. An operator can see the affected state without immediately modifying finance records. Collection tasks can then be adjusted against the current remaining balance.

The alternative would be a broad automatic repair. A bounded operation is easier to review, but preview and apply are not inherently atomic with other payment activity. I would not treat the preview as a guarantee that inputs have not changed.

### 3. Preserve financial history during a correction

A paid billing period can lead to an automatically generated later bill. If the earlier payment is corrected, deleting that later bill indiscriminately could remove a legitimate receipt. I added conditional cleanup of an associated generated bill, preserving it and warning the operator where related payment evidence exists.

| Illustrative correction scenario | Expected handling |
|---|---|
| Generated later bill has no payment evidence | Eligible for guarded cleanup |
| Later bill has recorded payment or linked receipt | Preserve it and flag for review |
| Later bill is unrelated to the corrected period | Leave unchanged |

The merged change includes this conditional behaviour. The table illustrates the design rather than reporting a new test run.

## Outcomes

Finance reliability changes, including the shared status calculation, scoped reconciliation and guarded payment correction, are recorded as merged. The CRM retained its separate Supabase identity and data layer during web hosting changes. No measured finance error-rate or reconciliation-time improvement is claimed.

## Reflection

I would reassess which finance states should be derived on read and which genuinely need to be stored for workflow or historical reasons. Where persisted state is necessary, I would make the relationship to the payment ledger explicit; the choice depends on query performance and audit requirements, not convenience alone.

I would also give reconciliation an input version or equivalent precondition and design payment corrections around a clear transaction boundary for related database changes. If a correction cannot safely be applied because new activity occurred, the operator should recompute it. For destructive operations I would evaluate reversible correction records or constrained transactions, subject to the business's retention rules.

Finally, I would agree with finance on month-end calendar conventions, rounding and currency semantics before treating edge cases as resolved. These are proposed improvements, not claims about the current implementation.
