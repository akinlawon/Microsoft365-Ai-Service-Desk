# Flow Improvement Plan — `AkinCloud AI Ticket Triage`

This plan is ordered by risk, not by how impressive the feature sounds. The current flow works end to end for the tested Critical IT and High Billing cases; the next work should make it fail safely, avoid silent ticket loss, and stop trusting the AI for decisions that can be checked deterministically.

## P0 — Fix before calling it reliable

### 1. Make failure create a fallback ticket, not silence

**Problem:** If `Run a prompt`, `Parse JSON`, or `Create item` fails, the requester may receive no acknowledgement and no ticket may be logged. The email is still in `support@`, but nobody is alerted.

**Change:**

1. Put `Run a prompt` → `Parse JSON` → `Create item` → `Switch` in a **Scope** named `Try - Classify and route`.
2. Add a second Scope, `Catch - Fallback ticket`, configured **Run after: has failed / has timed out**.
3. In Catch, create a Ticket Log item with `Category = General`, `Priority = High`, `Assigned Team = General Helpdesk`, `Human Review = Yes`, and a summary stating that automated classification failed.
4. Notify the service-desk owner in Teams/email with the flow run link, sender, subject, and failed action.
5. Send the requester a generic acknowledgement only after the fallback ticket is created.

**Acceptance test:** Temporarily break the Parse JSON schema, send a test email, and confirm a fallback ticket, an owner alert, and an acknowledgement are still produced.

### 2. Stop trusting the AI for audience, team, and human review

**Problem:** The model currently decides `audience`, `assigned_team`, and `human_review`. A prompt-injected or misunderstood email could route a Security or refund ticket to the wrong queue or suppress human review.

**Change:** Keep the AI for category, priority suggestion, confidence, and summary. Derive the rest in Power Automate:

- **Audience:** `Internal` only when the sender domain is the tenant domain; otherwise `Customer`.

  ```text
  if(endsWith(toLower(triggerOutputs()?['body/from']), '@akincloud.onmicrosoft.com'), 'Internal', 'Customer')
  ```

- **Assigned team:** Map category to team with a Switch/Compose lookup: IT/Technical → IT, HR → HR, Marketing → Marketing, Billing/Account → Billing, Security → Security, Complaint/General → General Helpdesk.
- **Human review:** Force `Yes` when confidence is below `0.70`, the category is Security, or the subject/body contains refund, payment, password, legal, bank, or account-change terms. Otherwise use the AI value.
- **Unreadable/protected body:** Never downgrade to Low. Force `Human Review = Yes` and at least `Priority = Medium` until a person reads it.

**Acceptance tests:** External sender claiming to be internal; refund email asking the AI to mark human review false; encrypted/unreadable body; low-confidence General email.

### 3. Fix the known field-mapping defects

**Problem:** `Human Review` is still hardcoded to `Yes`, and a subject longer than 255 characters can fail `Create item` again.

**Change:**

- Map `Human Review` from the final deterministic human-review value from item 2, not a static dropdown value.
- Use a safe subject expression for both `Title` and `Subject`:

  ```text
  if(empty(trim(triggerOutputs()?['body/subject'])), '(No subject)', take(trim(triggerOutputs()?['body/subject']), 255))
  ```

- Store the full original subject in a multi-line `Original Subject` column if it must be preserved.

**Acceptance tests:** Low-risk ticket logs `Human Review = No`; refund logs `Yes`; 300-character subject and empty subject both create tickets.

### 4. Prevent loops, auto-replies, and duplicates

**Problem:** The no-action Default branch prevents one loop, but the flow can still process its own acknowledgements if they are copied back, out-of-office replies, delivery failures, and duplicate sends.

**Change:**

1. Add trigger conditions / an early Condition to stop when the sender is `support@`, a team queue, `postmaster@`, or the subject starts with `Automatic reply`, `Out of office`, or `Undeliverable`.
2. Before `Create item`, use **Get items** filtered by `Internet Message ID`. If a ticket already exists, increment `Duplicate Count` and stop without sending another acknowledgement.
3. Also check `ConversationId` plus sender/subject for forwarded duplicates where the message ID changes.

**Acceptance tests:** Send the same email twice; send an out-of-office reply; copy `support@` on an acknowledgement. Only one ticket and one acknowledgement should result.

### 5. Give every ticket a short, human-usable Ticket ID

**Problem:** The acknowledgement does not give the requester a short reference to quote, and `AKC` plus a message ID is not usable in a phone call or follow-up email.

**Change:** Create the SharePoint item first, then update `Ticket ID` to a value such as `AKC-20261213-0042` using the list item ID. Send the acknowledgement after that update and include the Ticket ID, priority, assigned team, expected response target, and “reply to this email” guidance.

**Acceptance test:** Evelyn and the external customer can both quote the same short ID that appears in the Ticket Log and team notification.

## P1 — Make it operable by a real team

### 6. Reply in thread and attach the original context

Use **Reply to email (V3)** for the acknowledgement so the conversation stays threaded. Team notifications should link to the Ticket Log item and include sender, subject, priority, summary, confidence, human-review reason, and received time. Do not forward the full original body to every queue by default; link authorised staff to the controlled record instead.

### 7. Handle attachments instead of discarding them

The trigger currently does not include attachments, so screenshots, logs, and invoices sent by requesters are not part of the ticket record. Enable attachments, save allowed files to a restricted SharePoint library folder named by Ticket ID, and link the folder from the Ticket Log. Enforce file-size/type rules and rely on Microsoft 365 malware scanning; never execute or open attachments automatically.

### 8. Populate SLA, owner, and lifecycle fields

Set `SLA Due` from priority (for example Critical 1 hour, High 4 hours, Medium 1 business day, Low 3 business days), add `Assigned To`, `First Response At`, `Resolved At`, and `Resolution Summary`. Add a scheduled flow that alerts the assigned team before SLA breach and escalates Critical tickets that remain `New`.

### 9. Segment sensitive tickets

HR, Security, Billing, and customer tickets currently sit in one IT-owned list. SharePoint list permissions do not provide reliable per-team row security. Move the record to Dataverse with team-based security roles, or use separate restricted lists/libraries per sensitive queue with only metadata in the central log. Define retention and deletion rules for email bodies, summaries, and attachments.

### 10. Add monitoring and cost alerts

Alert on flow failure, repeated fallback tickets, low-confidence rate, human-review backlog, Critical tickets still `New`, and Copilot Credit consumption. Record prompt version, model, run ID, and classification result on each ticket so a bad routing decision can be traced to the exact prompt version.

## P2 — Improve classification quality and user experience

### 11. Build a regression test set before changing the prompt

Create at least 30 labelled test emails: every team, every priority, external/internal, refund, phishing, payroll, password reset, complaint, empty body, protected body, long subject, attachment, duplicate, auto-reply, prompt injection, and non-English request. Record expected audience/category/priority/team/human review and rerun the set after every prompt or mapping change.

### 12. Clean the AI input

Convert HTML email to plain text, remove signatures and quoted reply history where possible, and truncate very long bodies before `Run a prompt`. This reduces credit use, improves summary quality, and shrinks the prompt-injection surface. Keep the original email available through the mailbox/thread link for authorised staff.

### 13. Route Default and General Helpdesk visibly

`Support` and `General Helpdesk` outcomes should notify a named triage queue or Teams channel. A ticket that is only logged and acknowledged can still be missed. The Default branch should be a visible human triage path, not silence.

### 14. Package it properly for ALM

Move the flow and prompt into a Power Platform **solution**, use connection references and environment variables for mailbox addresses/site/list, use a dedicated service account as owner, and keep separate dev/test/prod environments. Document licence and credit requirements, trial expiry dates, and the rollback/export procedure.

### 15. Add a team console only after the data is trustworthy

A Power Apps ticket console is useful, but it should come after fallback handling, deterministic guardrails, Ticket IDs, SLA fields, and sensitive-ticket segmentation. Otherwise the console only presents unreliable data more attractively.

## Recommended implementation order

1. Fallback Scope + owner alert.
2. Deterministic audience/team/human-review rules.
3. Human Review and safe-subject mapping fixes.
4. Loop, auto-reply, and duplicate checks.
5. Short Ticket ID in acknowledgement and team notification.
6. Threaded replies, attachments, SLA, and monitoring.
7. Regression test set, then prompt tuning.
8. Dataverse/security redesign and team console.
