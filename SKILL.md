---
name: test-payload
description: Edit a CMIC claim TEST payload (JSON) for a named test case, such as DataEntryByPass or PayAll_BigBill. Use when the developer runs /test-payload or asks to prepare a payload for a test case. Asks for the new values, waits for confirmation, then returns the edited payload.
---

# Test payload by case

Edit a claim test payload that the developer pastes (or points to as a file). Each case changes a fixed set of fields. Edit the payload only: do not change source code, do not run git, do not commit.

Talk to the developer in the language they use.

## Workflow

1. **Case.** If no case was named, show the case list below and ask which one. Stop and wait.
2. **Payload.** If no payload was given, ask for it. Stop and wait.
3. **Read.** Find every field the case changes and its current value. Report missing fields (do not add them). If a field appears more than once (nested objects or arrays), list every occurrence.
4. **Values.** Ask only for the new values the case needs. Stop and wait.
5. **Confirm.** Show a table `Field | Before | After` and ask the developer to confirm. Stop and wait. Do not edit before they confirm.
6. **Output.**
   - A) the full edited JSON
   - B) the table of changed fields
   - C) missing fields, extra occurrences, anything not verified

Skip a question the developer has already answered (for example `/test-payload DataEntryByPass +1`), but always do step 5.

## Rules
- Change only the confirmed fields. Keep every other field, value and the field order unchanged.
- Never truncate or summarize the JSON. If it is too long to return in full, say so and edit a copy of the payload file instead.
- Keep date formats exactly as in the input (ISO 8601 with `.000Z`).
- For random IDs, keep the same length, prefix and character set as the original.
- Do not log, save or repeat personal data outside the edited payload.

## Cases

### DataEntryByPass
Change the dates so the claim is not detected as a duplicate (DupClaim).

Fields:
- billDtFrom
- billDtTo
- firstConsultationDt
- dischargeDate
- consultationDt
- treatmentDate
- symptomDate
- hospitalizationDate

Ask: the number of days to shift, or the new date for billDtFrom. Apply the same shift to all fields and keep the time part.

### PayAll_BigBill
Raise the bill so the claim uses up the remaining amount.

Fields: the bill amounts in `billingItems` and any related total amount fields. The exact names are not fixed yet: list the candidate fields found in the payload and ask the developer to confirm them.

Ask: the new total bill amount (or the amount to add), and how to split it if there are several billing items. Keep the totals consistent with the items.

## Adding a case
When the developer describes a new case and asks to save it, add it under "Cases" with its fixed fields and the values to ask for.
