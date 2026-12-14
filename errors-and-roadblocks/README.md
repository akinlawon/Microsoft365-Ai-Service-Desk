# Errors & Roadblocks Encountered

[← Back to Main Project README](../README.md)

Building **AkinCloud AI Service Desk** as a real hands-on project meant hitting real licensing, database, mapping, and Exchange Online issues—not just following a happy-path tutorial. This document records **every error and roadblock I encountered**, **why it happened**, and the **exact steps I used to sort it**.

---

## Quick Summary

| # | Error / Roadblock | Root Cause | Status |
|---|---|---|---|
| 1 | [AI Hub blocked — Dataverse database required](#1-ai-hub-blocked--dataverse-database-required) | Default environment lacked Dataverse | Resolved |
| 2 | [Prompt save & XRM connection failed](#2-prompt-save--xrm-connection-failed) | E3 + Power Automate Free had `0 MB` Dataverse capacity | Resolved |
| 3 | [Flow failed — Missing Copilot / AI Builder credits](#3-flow-failed--missing-copilot--ai-builder-credits) | Premium alone no longer includes runtime AI credits | Resolved |
| 4 | [625,000 credits purchased, `0` assigned](#4-625000-credits-purchased-0-assigned) | Credits existed at tenant level but weren't allocated to the environment | Resolved |
| 5 | [`Create item` failed — Subject too long (`1,884 > 255`)](#5-create-item-failed--subject-too-long-1884--255) | `Subject` field mapped to encrypted HTML `Body` | Resolved |
| 6 | [Encrypted internal bodies & customer acknowledgements](#6-encrypted-internal-bodies--customer-acknowledgements) | Lab Message Encryption rule encrypted `support@` mail | Mitigation planned |
| 7 | [`Human Review` always logged as `True`](#7-human-review-always-logged-as-true) | SharePoint field left hardcoded to `Yes` during testing | Fix planned |
| 8 | [Preventing duplicate routing to `support@`](#8-preventing-duplicate-routing-to-support) | `Default` `Switch` branch would re-email the intake mailbox | Resolved |

---

## 1. AI Hub Blocked — Dataverse Database Required

- **The Error:** When opening Power Automate AI Hub to create the `AkinCloud Ticket Classifier` prompt, Microsoft blocked access because no Dataverse database was available.
- **Reason (Why It Happened):** AI Builder prompts and custom models store their definitions and configuration inside Dataverse, and the `AkinCloud (default)` environment had not yet provisioned a Dataverse database.
- **Steps I Used to Sort It:**
  1. Opened **Power Platform admin center** and checked the `AkinCloud (default)` environment.
  2. Created/verified the Dataverse database and waited for provisioning to finish.
  3. Refreshed Power Automate **AI Hub** and confirmed **Prompts**, **AI models**, **Document automation**, and **Monitor activity** were unlocked.

![Dataverse required](../screenshots/07-AI-Builder-Dataverse-Required.png)
*Error state:* AI Hub blocked behind the missing Dataverse database requirement.

![AI hub available](../screenshots/08-AI-Hub-Prompts-Available.png)
*After fix:* Prompts and AI Hub tools unlocked once Dataverse provisioned.

---

## 2. Prompt Save & XRM Connection Failed

- **The Error:**
  - Saving the prompt returned: *"Something went wrong while saving your custom prompt. Try again later."*
  - Creating the shared mailbox trigger connection returned: *"Failed to create XRM connection reference"* (across both `support@akincloud.onmicrosoft.com` and `Trigger` connection names).
- **Reason (Why It Happened):** The lab tenant only had **Microsoft 365 E3 + Power Automate Free (`1/10000`)**, and Power Platform admin center showed Dataverse allocated capacity **`No`** (`0 MB` consumed), so Dataverse/Premium connectors could not initialize.
- **Steps I Used to Sort It:**
  1. Checked **Power Platform admin center → Dataverse** and **M365 Admin Center → Licenses** to isolate the exact missing capacity.
  2. Started a **Power Automate Premium trial** *(cancellation scheduled for **January 12, 2027**)*.
  3. Assigned the trial licence to the flow owner/admin account, waited for provisioning to propagate, recreated the custom prompt inside the flow, and reconnected the shared mailbox trigger cleanly.

![Prompt save failed error](../screenshots/29-Error-Prompt-Save-Failed.png)
*Error state 1:* Saving the custom prompt failed while Dataverse capacity was unallocated.

![XRM connection error support mailbox](../screenshots/30-Error-XRM-Connection-Support-Mailbox.png)
*Error state 2:* Creating a connection named `support@akincloud.onmicrosoft.com` returned *"Failed to create XRM connection reference."*

![XRM connection error invalid name](../screenshots/31-Error-XRM-Connection-Invalid-Name.png)
*Error state 3:* Retrying with connection name `Trigger` returned the same XRM error—confirming it was environment capacity, not naming.

![Dataverse capacity zero](../screenshots/32-RootCause-Dataverse-Capacity-Zero.png)
*Root cause 1:* `AkinCloud (default)` showed `Allocated capacity: No` and `Database consumed: 0 MB`.

![Only E3 and Power Automate Free licences](../screenshots/33-RootCause-E3-Free-Licences-Only.png)
*Root cause 2:* Tenant only held `Microsoft 365 E3` (`17/25`) and `Microsoft Power Automate Free` (`1/10000`).

![Premium trial required](../screenshots/10-Power-Automate-Premium-Trial-Required.png)
*After fix:* Started the Power Automate Premium trial to unlock Dataverse/Premium flow connectors.

---

## 3. Flow Failed — Missing Copilot / AI Builder Credits

- **The Error:** The first live run triggered cleanly (`Dec 13, 07:00 PM`, duration `4s`, Status `Failed`), and `Run a prompt` failed with:
  > *"Missing Copilot Credit or AI Builder credit capacity: You don't have Copilot Credit or AI Builder credit capacity in this environment."*
- **Reason (Why It Happened):** Power Automate Premium alone allows *building* prompts, not *running* them in production flows. AI Builder trials are discontinued for new customers, and new Premium licences no longer seed AI Builder runtime credits.
- **Steps I Used to Sort It:**
  1. Opened Run History to inspect the exact failed action (`Run a prompt`).
  2. Added a **Microsoft Copilot Studio trial** licence to gain access to Copilot Credits capacity.
  3. Noted the billing deadline: **cancel recurring billing before January 13, 2027** to prevent 1 paid licence from renewing.

![Flow run history failed](../screenshots/37-Error-Flow-Run-History-Failed.png)
*Error state 1:* Run history showing the first live internal outage test failed after `4s`.

![Missing AI credits](../screenshots/17-Flow-Failed-Missing-AI-Credits.png)
*Error state 2:* Inside `Run a prompt`, the exact error confirmed missing runtime AI credits.

![Copilot Studio trial licence](../screenshots/18-Copilot-Studio-Trial-Licence-Added.png)
*After fix:* Copilot Studio trial licence added to supply Copilot Credits.

---

## 4. 625,000 Credits Purchased, `0` Assigned

- **The Error:** Even after activating the Copilot Studio trial, the environment still showed no runtime capacity usable by the flow.
- **Reason (Why It Happened):** Licensing displayed **`625,000`** Copilot Credits available at the **tenant level**, but **`0` assigned** to the `AkinCloud (default)` environment.
- **Steps I Used to Sort It:**
  1. Opened **Power Platform admin center → Licensing → Copilot Studio** and confirmed `Purchased: 625,000 | Assigned: 0 | Consumed: 0`.
  2. Clicked **Manage Copilot Credits**, selected `AkinCloud (default)`, and allocated **20,000 credits** (deliberately capping it instead of assigning all 625,000 so I could observe real consumption safely).
  3. Verified **`Bill to my pay-as-you-go-billing plan`** remained unchecked.
  4. Resubmitted the failed flow run.

![Credits 625k purchased 0 assigned](../screenshots/38-RootCause-Credits-625k-Unassigned.png)
*Root cause:* Tenant showed `625,000` Copilot Credits purchased, yet `Assigned: 0` and `Consumed: 0`.

![Credits allocated](../screenshots/19-Copilot-Credits-Allocated-20000.png)
*After fix:* `20,000` credits allocated out of `625,000 available`, with pay-as-you-go disabled.

![Flow resubmitted](../screenshots/20-Flow-Resubmitted-After-Credits.png)
*Verification:* Failed flow run resubmitted once environment capacity was allocated.

---

## 5. `Create item` Failed — Subject Too Long (`1,884 > 255` Characters)

- **The Error:** Both `Run a prompt` and `Parse JSON` succeeded (proving AI runtime worked!), but SharePoint `Create item` failed because the **`Subject`** column received **1,884 characters**—exceeding SharePoint's **255-character** single-line text limit.
- **Reason (Why It Happened):** During field mapping, `Subject` was accidentally mapped to the dynamic email **`Body`** chip (which contained protected-message HTML from the Message Encryption rule) instead of the trigger **`Subject`**.
- **Steps I Used to Sort It:**
  1. Opened the failed run history to inspect the exact length error inside `Create item`.
  2. Opened the `Create item` designer pane and spotted `Subject` mapped to the `Body` dynamic chip.
  3. Removed `Body` from `Subject`, mapped the dynamic **`Subject`** value from the shared mailbox trigger, saved, and resubmitted—completing cleanly end-to-end.

![Subject too long](../screenshots/21-Flow-AI-Success-Create-Item-Subject-Too-Long.png)
*Error state:* `Run a prompt` and `Parse JSON` green, `Create item` failing on the `Subject` 255-character limit.

![Subject mapped to Body root cause](../screenshots/39-RootCause-Subject-Mapped-To-Body.png)
*Root cause:* Designer pane showing `Subject` mapped to the dynamic `Body` chip instead of `Subject`.

---

## 6. Encrypted Internal Bodies & Customer Acknowledgements

- **The Error / Issue:** Internal emails entered Power Automate as protected-message HTML (visible in `AKC-TEST-004`, where AI confidence dropped to `0.42` with summary *"The email contains a protected message whose contents are not visible"*), and early routed/acknowledgement mail arrived encrypted (`7:26 PM` padlock message in `billingsupport@`).
- **Reason (Why It Happened):** The tenant-wide Exchange Online Message Encryption transport rule applied to all internally sent mail, including automated replies from `support@akincloud.onmicrosoft.com`.
- **Steps Planned to Sort It:**
  1. Add an exception excluding sender `support@akincloud.onmicrosoft.com` from the Email Encryption transport rule so acknowledgements and routing alerts arrive readable.
  2. Keep encryption scoped narrowly to sensitive internal mail instead of blocking automation workflows.

![Billing team notification showing encrypted vs readable email](../screenshots/27-Billing-Team-Shared-Mailbox-Notification.png)
*Evidence:* In `billingsupport@`, the `7:26 PM` notification carries an encryption padlock while the `7:37 PM` message is readable plaintext.

---

## 7. `Human Review` Always Logged as `True`

- **The Error / Issue:** In [AkinCloud-Ticket-Log-Export-Sanitized.csv](../sample-data/AkinCloud-Ticket-Log-Export-Sanitized.csv), all 4 test tickets—including the low-risk `General` ticket—show `Human Review = True`.
- **Reason (Why It Happened):** During initial testing, the SharePoint `Create item` input for `Human Review` was left hardcoded to `Yes` instead of referencing the dynamic JSON output.
- **Steps Planned to Sort It:**
  1. Replace the hardcoded `Yes` with the dynamic `human_review` boolean from `Parse JSON`.
  2. Retest across Internal IT, External Billing (`true`), and low-risk General (`false`) tickets.

![Human Review hardcoded to Yes](../screenshots/35-RootCause-Human-Review-Hardcoded-Yes.png)
*Root cause:* `Create item` designer pane showing `Human Review` explicitly set to static `Yes` instead of dynamic `Body human_review`.

---

## 8. Preventing Duplicate Routing to `support@`

- **The Issue:** If the `Switch` `Default` branch emailed `support@akincloud.onmicrosoft.com`, any unmatched ticket would create a duplicate copy inside the intake mailbox that already received it.
- **Reason (Why It Happened):** The original email already lives in `support@` when it triggers the flow.
- **Steps I Used to Sort It:**
  1. Intentionally left the `Default` branch empty (`No Actions`).
  2. Unmatched tickets are still logged in `AkinCloud Ticket Log` and still receive an automated acknowledgement after the `Switch` block.

![Complete flow design showing no-op Default branch](../screenshots/16-Flow-Complete-Design.png)
*After fix:* `Default` branch intentionally shows `0 Actions` to prevent duplicate `support@` emails.

---

[← Back to Main Project README](../README.md) · [Curated Screenshot Walkthrough](../SCREENSHOT-WALKTHROUGH.md)
