# Engineering tickets · Enterprise CRM System

[Project reflection](README.md)

**Reading guide:** Merged means a change was integrated into source history; Implemented describes recorded implementation work; Feature branch or Development iteration indicates work whose final integration is not established here; Technical review and Research do not imply implementation. Verified locally, Verified workflow and Deployment checks recorded indicate the specific checks described, not a comprehensive assurance of production behaviour.

**Acceptance vs evidence:** Acceptance criteria are illustrative scenarios unless the evidence section specifically reports a completed check. Example data is fictional; source code, private issue links and internal records are excluded.

**Record type:** Retrospective engineering work log. IDs were assigned for this portfolio; they are not original issue-tracker IDs. The entries cover features, fixes, reviews and research, not a count of independently shipped tickets.

The case covers customer onboarding and finance workflows in a separate Supabase-backed internal CRM.

## Start here — selected engineering decisions

- [CRM-03 — Validate the first billing cycle before serialising dates](#crm-03)
- [CRM-04 — Use one rule for receivable status and remaining balance](#crm-04)
- [CRM-05 — Recalculate affected receivables from recorded payments](#crm-05)
- [CRM-13 — Preview a bounded reconciliation before updating receivable status](#crm-13)
- [CRM-14 — Revisit a generated next-cycle bill when an earlier payment is corrected](#crm-14)

---

<a name="crm-01"></a>

## CRM-01 · Capture customer source and optional context

**Implemented**

**Problem**

A predefined source category could identify the acquisition channel but left staff nowhere to record the specific referral or event.

**My contribution / approach**

I worked on the create, edit and detail paths for an optional source remark associated with the selected source. Keeping the category and remark distinct allowed category-based grouping while preserving business context.

**Acceptance criteria**

- Create a synthetic customer with a predefined source and a short remark, then verify both on the detail view.
- Edit or clear the optional remark without changing the selected category.
- An existing customer without a remark remains readable and editable.

**Evidence and scope**

The create/edit change is documented implementation work; production schema application was not established.

<a name="crm-02"></a>

## CRM-02 · Disambiguate the amount for each billing cycle

**Implemented**

**Problem**

Staff could interpret the recurring amount field as the total value of the contract. That input affected every generated receivable.

**My contribution / approach**

I confirmed the business meaning with the user and renamed the field and its validation message to describe the total for one billing cycle. I scoped the label change to customer onboarding so a similar label in contract creation kept its existing meaning.

**Acceptance criteria**

- Onboarding labels the input as the amount for each payment cycle.
- Submitting an incomplete form refers to the same period-specific wording.
- A synthetic customer’s generated period uses the entered recurring amount without treating it as an amount for the whole contract.

**Evidence and scope**

The targeted wording was agreed with the user and the form change is recorded.

<a name="crm-03"></a>

## CRM-03 · Validate the first billing cycle before serialising dates

**Implemented**

**Problem**

Customer creation could fail with an invalid date when deriving the first cycle end. The form error hid the failing calculation.

**My contribution / approach**

I traced the failure to an incorrect nested month mutation and corrected the calculation. I added an input validity check before serialising the date so invalid input is handled inside the onboarding flow.

**Acceptance criteria**

- A valid start date and supported cycle produce a valid first period.
- An impossible or malformed date produces a validation error rather than a generic server exception.
- A month-end fixture is compared against the business-approved calendar convention before claiming the edge case is resolved.

**Evidence and scope**

The recorded fix addresses the invalid-date failure. Month-end behaviour remains an illustrative case pending agreement on the calendar rule.

<a name="crm-04"></a>

## CRM-04 · Use one rule for receivable status and remaining balance

**Merged**

**Problem**

The same period could appear due in the customer view and settled in the finance flow if separate screens calculated status differently.

**My contribution / approach**

I introduced a shared status calculation based on the period amount, posted payments and due date. The covered states include unpaid, partial, paid and overdue. A remaining-balance calculation clamps the amount at zero for settled or overpaid periods.

**Acceptance criteria**

- An open period with zero payments is unpaid. Paying part of it before the due date makes it partial.
- Once due date has passed, an outstanding balance is overdue. A settled period stays paid.
- A paid or overpaid period displays zero remaining, and the finance and customer views agree.

**Evidence and scope**

The authored finance hardening commit contains the shared calculation and evidence of a merge. The statuses here describe the committed rule.

<a name="crm-05"></a>

## CRM-05 · Recalculate affected receivables from recorded payments

**Merged**

**Problem**

Adding, editing or correcting a payment can change a period’s status and the customer’s outstanding balance. Updating only one screen would leave old data visible elsewhere.

**My contribution / approach**

I worked across payment creation, payment history and receivable reconciliation. Recalculation derives the affected receivable values from payment records, using the shared amount and status rules. The reconciliation path gives operations a way to correct legacy inconsistencies.

**Acceptance criteria**

- With two synthetic periods, post a partial payment to one period and verify the other is unchanged.
- Correct the posted payment and confirm payment history, remaining balance and receivable status agree.
- Run reconciliation again with unchanged records and confirm the financial result remains stable.

**Evidence and scope**

The merged finance change records payment-history updates and the reconciliation endpoint. These scenarios specify business acceptance and are not a timed production result.

<a name="crm-06"></a>

## CRM-06 · Keep collection follow-up aligned with finance state

**Merged**

**Problem**

A task list based on stale status can send staff to follow up on a settled period or miss an overdue one.

**My contribution / approach**

I updated the collection workflows as part of finance hardening. Task generation and updates work with the same outstanding-balance and status concepts used by the receivable and customer views.

**Acceptance criteria**

- An overdue synthetic period with an outstanding amount remains eligible for collection as defined by the workflow.
- After reconciling a full payment, the affected period is no longer represented as an outstanding debt.
- A permitted operator can update a collection task without altering an unrelated customer’s receivable.

**Evidence and scope**

The merged finance commit includes task generation and task update changes. Operational adoption is outside the available measurements.

<a name="crm-07"></a>

## CRM-07 · Keep expense entry and history consistent

**Merged**

**Problem**

Finance staff entered expenses and later reviewed them in a different view. Category handling needed to stay consistent across entry and reporting.

**My contribution / approach**

I worked on the expense entry and history workflows and introduced a shared definition for expense categories. This reduced divergent labels between writing and reviewing a record.

**Acceptance criteria**

- A synthetic expense can be entered with a valid category and appears in history with the expected label.
- Existing expense records remain readable.
- An incomplete entry receives validation feedback without silently creating a partial record.

**Evidence and scope**

The merged finance change includes expense entry and history, and the shared category definitions. This ticket does not assert a new financial metric.

<a name="crm-08"></a>

## CRM-08 · Limit correction of mistaken customer records to admins

**Implemented**

**Problem**

Staff needed a way to correct a mistakenly created customer while protecting related contracts, payments and other linked records.

**My contribution / approach**

I implemented an admin-visible correction action with confirmation and a server-side role check. The design explicitly considered linked data in dependency order. The behaviour of an interrupted deletion remains a separate verification question.

**Acceptance criteria**

- A non-admin account cannot perform the deletion through the UI or server action.
- Cancelling confirmation leaves the synthetic customer and associated records in place.
- An authorised correction handles the documented dependencies, and a controlled failure is checked separately for partial changes.

**Evidence and scope**

The documented change covers the application-side role check. Broader database access controls and failure guarantees are outside this case’s verified scope.

<a name="crm-09"></a>

## CRM-09 · Search customer records and summarise the customer portfolio

**Implemented**

**Problem**

Staff needed to see the customer portfolio and reach a particular account without scrolling through a flat list. Summary counts also needed to agree with the underlying data.

**My contribution / approach**

I built the customer list and supported service-manager lookups, then connected the view to a statistics endpoint for the dashboard summary. This kept the customer record as the anchor and separated aggregate counts from record-level navigation.

**Acceptance criteria**

- Search synthetic customers and open the intended record.
- A service-manager fixture displays the assigned manager consistently across the customer views that use it.
- For a controlled set of records, compare the summary counts with their underlying customer states.

**Evidence and scope**

Authored customer-foundation and customer-statistics commits establish both UI and API. The case omits confidential company and portfolio figures.

<a name="crm-10"></a>

## CRM-10 · Record customer churn with validation and a history view

**Merged**

**Problem**

Leaving customers active obscured follow-up and reporting. A second churn entry for the same customer could also make the history misleading.

**My contribution / approach**

I hardened the churn register and its detail/list views. The endpoint requires an allowed role and a valid date and reason, checks existing status and updates the customer lifecycle state alongside the recorded event. The history gives staff a place to inspect what happened.

**Acceptance criteria**

- An authorised operator records a synthetic churn event with a valid reason and date. The customer’s lifecycle state and history both show the change.
- Missing or invalid dates are rejected before creating the event.
- A repeated churn request is rejected and a user outside the allowed roles cannot register churn.

**Evidence and scope**

The merged finance workflow commit includes the churn endpoint and both views. Recovery after a partial database failure needs separate verification.

<a name="crm-11"></a>

## CRM-11 · Create structured service contracts linked to customers

**Implemented**

**Problem**

Staff needed to capture a customer’s agreement separately from subsequent recurring receivables and retain details such as status, billing terms and renewals.

**My contribution / approach**

I built the contract creation and listing workflow around the customer identifier. The submitted record captures agreement dates, contract amount, payment-cycle terms and renewal settings. It can reference a previous contract while identifying the current record separately.

**Acceptance criteria**

- Create a synthetic contract for a selected customer and confirm the listed record retains that association.
- Verify that missing required customer, contract number, name or amount is rejected.
- Create a replacement fixture with a previous-contract link and confirm both record identities are retained.

**Evidence and scope**

Authored CRM version history and the contract creation and listing routes support the workflow. Its scope is the agreement record. Document storage is a separate reference in the overall CRM case.

<a name="crm-12"></a>

## CRM-12 · Preserve CRM data and identities during the web deployment change

**Deployment checks recorded**

**Problem**

The public website and staff member portal could move hosting together, but the CRM used a different database, authentication and attachment system. A coupled migration would also move working CRM identities and documents.

**My contribution / approach**

I kept the CRM on its managed Supabase data layer while treating application hosting as a separate change. The verification checked that existing users and attachments were still reached through the CRM’s own workflow after the web deployment change.

**Acceptance criteria**

- An approved synthetic staff account can sign in to the moved application without recreating its CRM identity.
- A previously stored synthetic customer record and attachment are still present.
- Changes to the website/member portal deployment do not require replacing CRM account records.

**Evidence and scope**

The historical deployment record shows the decision to retain Supabase and the subsequent application/site verification. End-user smoke-test scope is recorded separately from the source change.

<a name="crm-13"></a>

## CRM-13 · Preview a bounded reconciliation before updating receivable status

**Merged**

**Problem**

Staff needed to find stale receivable statuses without immediately applying broad changes to live finance records.

**My contribution / approach**

I added separate preview and apply modes to the reconciliation endpoint. A permitted operator can scope the run to a customer or receivable and inspect sampled differences. Applying the same scope updates stale status and completes or retargets active collection tasks using the current balance and due date.

**Acceptance criteria**

- Preview one synthetic customer with a stale receivable status. The result reports differences and leaves the stored statuses and tasks unchanged.
- Apply the scoped correction. The receivable updates, and an active collection task is completed or retargeted according to the balance.
- Repeat preview after applying and verify the corrected status no longer appears as a mismatch. A role outside the permitted scope cannot run reconciliation.

**Evidence and scope**

The merged finance hardening change contains the role check, bounded preview and apply logic with result counters. The acceptance examples describe a controlled replay against synthetic data.

<a name="crm-14"></a>

## CRM-14 · Revisit a generated next-cycle bill when an earlier payment is corrected

**Merged**

**Problem**

Marking a period as paid could generate the next receivable. If a payment was later corrected and the earlier period became unpaid, that generated bill might need review. Removing it automatically after a subsequent payment would discard valid history.

**My contribution / approach**

I implemented cleanup on qualifying payment-history corrections. The code identifies the next receivable generated from that specific settled period. It removes an unpaid generated record and its related collection tasks only when there is no evidence of a receipt. When a payment or linked record exists, it preserves the bill and returns a warning.

**Acceptance criteria**

- Correct a synthetic first-period payment from fully paid to outstanding. An associated generated next bill with no receipt can be removed with its collection task.
- Repeat with an already-paid next bill or one with a linked receipt. It stays available and the response flags the reason.
- Leave an unrelated customer’s bill and a separately created later bill unchanged.

**Evidence and scope**

The merged payment-history work contains this guarded cleanup and warning path. A replay with interrupted or concurrent payment changes remains open.
