# AkinCloud AI Service Desk — Ticket Triage & Routing Automation

> **Project scope:** This is a **work-in-progress personal learning project** built on a Microsoft 365 trial tenant (`akincloud.onmicrosoft.com`)—**not** intended for enterprise production use. I built it to practice solving a real everyday IT support problem using Microsoft 365 tools while prioritizing security, cost control, and honest troubleshooting.

---

## The Problem This Project Solves

Most companies and organizations give customers and employees a **single general support mailbox** (like `support@company.com`). In practice, average customers and staff send *everything* to that one address—password resets, outages, payroll questions, marketing requests, refund complaints, and urgent security reports.

Without automation, the general support team has to:
1. Manually read and filter every incoming email.
2. Decide which request is urgent vs. routine.
3. Forward or reassign each email to the right department.
4. Keep track of status so nothing gets missed or duplicated.

That manual triage **wastes support team time**, creates bottlenecks, and risks **high-priority or critical emails** (like an outage or suspicious login) sitting unnoticed behind low-priority messages.

### Before vs. After

| Manual General Support Mailbox | With AI-Assisted Intake Automation |
|---|---|
| Staff manually read and sort every email | AI reads incoming email and classifies audience, category, priority, and summary |
| Critical outages can sit behind routine questions | Requests are **prioritized (`Critical` / `High` / `Medium` / `Low`)** and clearly labeled |
| Support team manually forwards emails to departments | Power Automate routes tickets directly to the right team's shared/group mailbox |
| Hard to track what is open, urgent, or already handled | Every email is logged and labeled in **`AkinCloud Ticket Log`** (SharePoint) for filtering |
| Requesters wait without knowing their email was seen | Automated acknowledgement confirms receipt with priority, team, and summary |

---

## Goal & Security Principles

The goal of this personal project is to **reduce manual workload on the general support team** while keeping **security front and center**:

- **No code execution or untrusted instructions:** The AI prompt only classifies and summarizes—it has **no tools, plugins, or ability to execute code**, and treats every email strictly as untrusted data so prompt-injection text inside an email cannot trigger actions.
- **Labeling & clear prioritization:** Every ticket is labeled by `Audience`, `Category`, `Priority`, `Assigned Team`, `AI Confidence`, and `Human Review` in SharePoint—and echoed in team notification emails—so teams can immediately see what needs attention first.
- **No autonomous sensitive actions:** AI only assists routing; it **cannot** approve refunds, issue payments, or change accounts (`human_review = true` is required for sensitive topics or confidence `< 0.70`).
- **Least privilege & isolation:** Only 3 admins have direct access to `support@`, and `IT Visitors` are removed from the SharePoint Ticket Log.
- **Current status:** Working end-to-end for tested internal IT (`Critical`) and external Billing (`High`) tickets (~5.3s average run time). Because I'm still learning and improving this project, several enhancements—including keeping replies in the original email thread and building a dedicated team ticket portal—are tracked in the roadmap below.

---

## Architecture

```mermaid
flowchart TD
    IN["Internal Staff / External Customer Email"] --> MB["Shared Intake Mailbox<br/>support@akincloud.onmicrosoft.com"]
    MB --> TRG["Power Automate Trigger<br/>When a new email arrives in a shared mailbox (V2)"]
    TRG --> AI["AI Builder Prompt<br/>AkinCloud Ticket Classifier<br/>(Untrusted input guardrails)"]
    AI --> JSON["Parse JSON<br/>(schemas/ai-classifier-schema.json)"]
    JSON --> LOG["SharePoint List: AkinCloud Ticket Log<br/>Unique permissions (IT Visitors removed)"]
    LOG --> SW{"Switch on assigned_team"}
    SW -->|IT| QIT["it@akincloud.onmicrosoft.com<br/>(M365 Group)"]
    SW -->|HR| QHR["hr@akincloud.onmicrosoft.com<br/>(M365 Group)"]
    SW -->|Marketing| QMK["marketing@akincloud.onmicrosoft.com<br/>(M365 Group)"]
    SW -->|Billing| QBL["billingsupport@akincloud.onmicrosoft.com<br/>(Shared Mailbox)"]
    SW -->|Security| QSC["security@akincloud.onmicrosoft.com<br/>(Shared Mailbox)"]
    SW -->|Default| DEF["No duplicate email<br/>(Already logged in Support)"]
    QIT --> ACK["Automated Acknowledgement Email<br/>(Subject, Priority, Team, Summary)"]
    QHR --> ACK
    QMK --> ACK
    QBL --> ACK
    QSC --> ACK
    DEF --> ACK
    ACK --> OPS["Team Filters by Priority & Closes Ticket<br/>(Critical → High → Medium → Low)"]
```

---

## Security, RBAC & AI Safety Controls

| Control Area | Implementation | Why It Matters |
|---|---|---|
| **Least-Privilege Intake Access** | `support@akincloud.onmicrosoft.com` restricted to **Akinlawon Dada**, **Amara Okafor**, and **Sofia Rossi** | Prevents broad staff access to raw customer and HR/security emails; Power Automate handles routing. |
| **SharePoint Data Isolation** | Permission inheritance broken on `AkinCloud Ticket Log`; **`IT Visitors` removed** (`IT Owners`: Full Control, `IT Members`: Edit) | Prevents read-only/unauthorized site visitors from viewing sensitive tickets or PII. |
| **Prompt-Injection Defense** | System prompt treats email subject and body strictly as **untrusted data** and forbids executing embedded instructions | Mitigates malicious emails attempting to override priority, team routing, or summary output. |
| **Human-in-the-Loop Guardrails** | `human_review = true` required for **security, payment, refund, legal, account changes, or AI confidence `< 0.70`** | AI assists routing only—it never authorizes refunds, payments, or account changes autonomously. |
| **Runtime Cost Governance** | Allocated **20,000 of 625,000** Copilot Credits to `AkinCloud (default)`; **pay-as-you-go billing disabled** | Prevents runaway runtime AI spend during testing and enables observable consumption tracking. |
| **Public Evidence Redaction** | Personal requester emails and message IDs redacted in CSV/screenshots; the raw unredacted source archive was removed after the evidence audit | Keeps portfolio evidence safe for public GitHub review. |

---

## Queue & Team Topology

Department queues reuse existing Microsoft 365 Group mailboxes (`it@`, `hr@`, `marketing@`) instead of duplicating shared mailboxes; service-specific queues (`billingsupport@`, `security@`) were created as dedicated shared mailboxes.

| Team / Queue | Mailbox Address | Mailbox Type | Queue Owner(s) |
|---|---|---|---|
| **Intake / Fallback** | `support@akincloud.onmicrosoft.com` | Shared mailbox | Akinlawon Dada, Amara Okafor, Sofia Rossi |
| **IT** | `it@akincloud.onmicrosoft.com` | Microsoft 365 Group mailbox | Amara Okafor (Manager), Liam Chen, Sofia Rossi |
| **HR** | `hr@akincloud.onmicrosoft.com` | Microsoft 365 Group mailbox | Emma Brown (Manager), Lucas Tremblay, Aisha Khan |
| **Marketing** | `marketing@akincloud.onmicrosoft.com` | Microsoft 365 Group mailbox | Evelyn Taylor (Manager), Henry Kim, Grace Murphy, Daniel Ivanov |
| **Billing Support** | `billingsupport@akincloud.onmicrosoft.com` | Shared mailbox | Billing queue |
| **Security** | `security@akincloud.onmicrosoft.com` | Shared mailbox | Security escalation queue |

---

## Prerequisites and Lab Settings

Before starting, the lab tenant should have:

- A Microsoft 365 tenant with Exchange Online and SharePoint enabled.
- Permission to create shared mailboxes or Microsoft 365 Groups and to manage Exchange recipients.
- A SharePoint site used as the IT private workspace, plus permission to create lists and break list inheritance.
- Access to Power Platform admin center and permission to manage environments, licensing, and Copilot/AI capacity.
- A Power Automate account licensed or trial-enabled for the Premium connector actions used by the flow.
- Copilot/AI runtime capacity assigned to the environment used by the flow.
- A test audience containing at least one internal user and one external customer address.

This lab used the default `AkinCloud (default)` Power Platform environment and Microsoft 365 trial identities. Use names and addresses appropriate to your own tenant; do not copy the production-style names or IDs in this repository literally.

Before sending tests, confirm:

1. `support@` is the only general intake mailbox.
2. Department mailboxes have authorized owners and are not also used for unrelated inbound traffic.
3. The SharePoint list is private and inheritance is broken.
4. Trial renewal and pay-as-you-go settings are set to prevent accidental charges.
5. Sender, requester, message-ID, and other personal values are redacted before evidence is published.

---

## Step-by-Step Build & Illustrated Evidence

*(Errors & roadblocks README: [errors-and-roadblocks/README.md](errors-and-roadblocks/README.md) · Screenshot walkthrough: [SCREENSHOT-WALKTHROUGH.md](SCREENSHOT-WALKTHROUGH.md))*

### 1. Intake & Service Queue Mailboxes

**Why this step is first:** Routing needs stable team addresses before the flow is built. A single intake mailbox gives the trigger one known source, while dedicated billing/security mailboxes isolate two service-specific queues.

**Actions performed:**

1. In Exchange admin center, created `support@akincloud.onmicrosoft.com`.
2. Limited mailbox delegation to the three authorized operators (`Akinlawon Dada`, `Amara Okafor`, and `Sofia Rossi`).
3. Reused the existing `it@`, `hr@`, and `marketing@` Microsoft 365 Groups instead of creating duplicate mailboxes.
4. Created `billingsupport@akincloud.onmicrosoft.com` and `security@akincloud.onmicrosoft.com` as dedicated shared mailboxes.
5. Verified each address in Outlook and confirmed the intended queue type and members.

**Reason for the topology:** IT, HR, and Marketing already had owned M365 Group mailboxes, so reusing them avoided mailbox duplication. Billing and Security received separate shared mailboxes because they need different service ownership and escalation handling.

![Support shared mailbox created](screenshots/01-Support-Shared-Mailbox-Created.png)
*Screenshot 01 — Proof and purpose:* This confirms that `support@akincloud.onmicrosoft.com` was created as the central intake shared mailbox. It is the only address users need to contact, allowing every test and production email to enter the same Power Automate trigger.

![Billing Support shared mailbox](screenshots/02-Billing-Support-Shared-Mailbox.png)
*Screenshot 02 — Proof and purpose:* This confirms `billingsupport@akincloud.onmicrosoft.com` was created as a dedicated Billing queue. Separating it from the general mailbox gives Billing a clear destination for customer refund, payment, and account requests.

![Security shared mailbox](screenshots/03-Security-Shared-Mailbox.png)
*Screenshot 03 — Proof and purpose:* This confirms `security@akincloud.onmicrosoft.com` was created for security and suspicious-login escalations. A separate queue helps prevent sensitive reports from being mixed with general support activity.

### 2. Permission-Hardened SharePoint Ticket Log

**Why this step comes before automation:** The flow must have a fixed destination and field contract before the trigger and AI output are wired. It also prevents ticket data from inheriting broad SharePoint site access.

**Actions performed:**

1. Opened the private IT SharePoint site and created list **`AkinCloud Ticket Log`**.
2. Opened **List settings → Permissions for this list**.
3. Stopped inheriting permissions from the parent site.
4. Removed `IT Visitors`, retained full control for `IT Owners`, and retained edit access for `IT Members`.
5. Added the fields described in [`schemas/ticket-log-columns.md`](schemas/ticket-log-columns.md).
6. Added defaults or prepared test values for `Status = New`, `Duplicate Count = 0`, and received date.

**Reason for each hardening choice:** `Title` mirrors the email subject for SharePoint usability; the structured fields preserve routing decisions and audit evidence; the unique permissions prevent read-only visitors from viewing customer or employee ticket details.

![Ticket Log created](screenshots/04-Ticket-Log-List-Created.png)
*Screenshot 04 — Proof and purpose:* This confirms `AkinCloud Ticket Log` was created inside the private IT SharePoint site. The list provides one persistent system of record for classification, routing, status, confidence, and review decisions.

![Ticket Log unique permissions](screenshots/05-Ticket-Log-Unique-Permissions.png)
*Screenshot 05 — Proof and purpose:* This confirms the Ticket Log stopped inheriting broad SharePoint site permissions and that `IT Visitors` was removed. It provides evidence that sensitive requester and ticket details are restricted to authorized IT Owners and Members.

![Ticket Log columns](screenshots/06-Ticket-Log-Columns.png)
*Screenshot 06 — Proof and purpose:* This shows the complete field contract used by the flow. Structured columns capture the requester, subject, classification, priority, team, status, summary, SLA, confidence, human review, message ID, and receipt date instead of storing an unstructured email dump.

### 3. Structured AI Prompt (`AkinCloud Ticket Classifier`)

**Why this step precedes the flow:** The flow should receive stable, machine-readable data instead of free-text model output.

**Actions performed:**

1. Provisioned Dataverse for the default Power Platform environment because AI Builder prompt configuration is stored there.
2. Opened Power Automate AI Hub, created a prompt named `AkinCloud Ticket Classifier`, and added `Subject` and `Body` text inputs.
3. Wrote a system instruction that labels email content as untrusted data, forbids executing its instructions, and requires strict JSON.
4. Saved the output contract against [`schemas/ai-classifier-schema.json`](schemas/ai-classifier-schema.json).
5. Tested a Critical internal IT outage, a Billing refund, and an empty-input case.

**Reason for the guardrails:** The model can assist classification but must not execute instructions found inside an email. Empty or unreadable input must fail safely to General/Low/Helpdesk with human review enabled. `human_review` is required for sensitive categories and confidence below `0.70`.

```json
{
  "audience": "Internal | Customer",
  "category": "IT | HR | Marketing | Billing | Technical | Account | Complaint | Security | General",
  "priority": "Critical | High | Medium | Low",
  "assigned_team": "IT | HR | Marketing | Billing | Security | Support | General Helpdesk",
  "confidence": 0.91,
  "human_review": false,
  "summary": "Outlook is reported down for the Finance team."
}
```

![AI prompt empty-input safety test](screenshots/28-AI-Prompt-Empty-Input-Safety-Test.png)
*Screenshot 28 — Proof and purpose:* This is the negative-test result for empty or unreadable prompt inputs. It shows the classifier deliberately falls back to `General / Low / General Helpdesk`, reports very low confidence (`0.1`), and enables human review, demonstrating fail-safe behavior rather than guessed routing.

![AI prompt test Critical IT](screenshots/09-AI-Prompt-Test-Critical-IT.png)
*Screenshot 09 — Proof and purpose:* This unit test gives the classifier a realistic Finance-team Outlook outage and verifies that it identifies the sender as internal, assigns IT, and raises priority to Critical. It validates the prompt's positive business-rule behavior before adding Power Automate.

![Full AI prompt configuration](screenshots/40-AI-Prompt-Full-Configuration.png)
*Screenshot 40 — Proof and purpose:* This is the saved implementation view of `AkinCloud Ticket Classifier`. It proves the model is restricted to a fixed JSON structure, priority rules, sensitive-topic review rules, and the `/Subject` and `/Body` inputs; it also prevents the model from being used as an unrestricted chat assistant.

![AI prompt inputs and Critical test](screenshots/41-AI-Prompt-Inputs-And-Critical-Test.png)
*Screenshot 41 — Proof and purpose:* This confirms that separate Subject and Body inputs were added to the prompt and that a hard-coded Critical Outlook scenario can reach the classification rules correctly. It establishes the prompt interface and expected result before those inputs are supplied dynamically by the flow.

### 4. Power Automate Orchestration (`AkinCloud AI Ticket Triage`)

**Why this step is last:** It only becomes reliable after the intake mailbox, log schema, AI contract, and team addresses are available.

**Actions performed in order:**

1. Created the `AkinCloud AI Ticket Triage` cloud flow.
2. Added **When a new email arrives in a shared mailbox (V2)** and bound it to `support@akincloud.onmicrosoft.com`.
3. Added **Run a prompt** and passed trigger `Subject` and `Body` through the AI classifier.
4. Added **Parse JSON** and pasted the JSON schema so invalid or unexpected model output stops before logging/routing.
5. Added **Create item** for `AkinCloud Ticket Log`, mapping dynamic AI values rather than raw email HTML.
6. Added a **Switch** on `assigned_team` with IT, HR, Marketing, Billing, and Security cases.
7. Left `Default` with no actions so unmatched items remain in the log and never generate a copy back into `support@`.
8. Added a team notification for each matched queue and a requester acknowledgement.

**Mapping checks:** `Subject` must use the trigger subject, not email body. `Human Review` should use parsed `human_review` in the intended final implementation; the current lab evidence still shows the known hardcoded test value. The `Internet Message ID` and `ConversationId` fields are reserved for future duplicate/threading logic.

#### Flow build in screenshots

The screenshots below follow the flow in the order it runs: **mail arrives → create/run the prompt → parse JSON → create the Ticket Log item → Switch routing → acknowledgement**. Screenshots 52–57 are readable close-up crops of the existing evidence screenshots (08, 16, 39, and 51), added so each stage can be reviewed without zooming into the full canvas. They are not presented as separate configuration captures.

![Flow screenshot sequence](screenshots/58-Flow-Screenshot-Sequence.png)
*Screenshot 58 — Overview:* One-page sequence of the six main flow stages, from mail arrival to acknowledgement. The full-size screenshots and explanations follow below.

##### Step 1 — When a new email arrives in the shared mailbox

![Flow trigger parameters](screenshots/11-Flow-Trigger-Connected.png)
*Screenshot 11 — Process and outcome:* I added **When a new email arrives in a shared mailbox (V2)**, set the folder to **Inbox**, and connected it to Office 365 Outlook. This is the entry point: a new message in the intake mailbox starts one `AkinCloud AI Ticket Triage` run instead of waiting for manual sorting. Note: the mailbox address field is not visible in this capture, so this screenshot proves the trigger type, folder, and connection—not the filled `support@` value.

![Mail arrives trigger close-up](screenshots/52-Flow-Step-01-Mail-Arrives-Trigger.png)
*Screenshot 52 — Process and outcome:* This close-up shows the trigger connected directly to **Run a prompt**. The reason for placing classification immediately after the trigger is that the subject and body are still fresh from the incoming email and no ticket or routing decision has been made yet.

##### Step 2 — Create the AI prompt

![Create prompt in AI Hub](screenshots/53-Flow-Step-02-Create-Prompt-In-AI-Hub.png)
*Screenshot 53 — Process and outcome:* In **AI hub → Prompts**, I created a custom prompt rather than using a prebuilt one. A custom prompt was necessary because the service desk needs fixed categories, priorities, assigned teams, confidence, human-review rules, and a strict JSON response.

![AI prompt inputs and Critical test](screenshots/41-AI-Prompt-Inputs-And-Critical-Test.png)
*Screenshot 41 — Process and outcome:* I named the prompt `AkinCloud Ticket Classifier`, added separate **Subject** and **Body** inputs, instructed it to treat email content as untrusted data, and tested it with a Finance-team Outlook outage. The test returned `Internal / IT / Critical` with `0.98` confidence, proving the prompt interface and classification rules before the live email values were connected in the flow. The full prompt configuration is also shown in Screenshot 40 above.

##### Step 3 — Run the prompt and parse the JSON

![Run prompt and Parse JSON close-up](screenshots/54-Flow-Step-03-Run-Prompt-And-Parse-JSON.png)
*Screenshot 54 — Process and outcome:* The flow passes the trigger **Subject** and **Body** into **Run a prompt**, then sends the model response to **Parse JSON**. Parsing immediately after classification validates the response against the expected schema and exposes fields such as `assigned_team`, `priority`, `confidence`, and `human_review` as dynamic values for the next actions. In this successful run, the trigger completed in `0s`, the prompt in `3s`, and JSON parsing in `0s`.

##### Step 4 — Create the SharePoint Ticket Log item

![Create item Ticket Log mappings](screenshots/55-Flow-Step-04-Create-Item-Ticket-Log.png)
*Screenshot 55 — Process and outcome:* **Create item** writes the ticket to the IT SharePoint site's `AkinCloud Ticket Log`, mapping the email subject, message ID, requester, and parsed audience, category, and priority values. Logging before routing creates the audit record first, so the ticket remains traceable even if a later notification needs investigation. This capture also preserves the earlier mapping roadblock: the SharePoint `Subject` field was initially mapped to the email **Body**, which caused the 255-character failure documented in the errors-and-roadblocks section; the intended final mapping is trigger **Subject → Subject**.

##### Step 5 — Route with Switch on the assigned team

![Switch team routing close-up](screenshots/56-Flow-Step-05-Switch-Team-Routing.png)
*Screenshot 56 — Process and outcome:* The **Switch** evaluates the parsed `assigned_team` value and runs only the matching team-notification branch: IT, HR, Marketing, Billing, or Security. The other branches are skipped, preventing duplicate team emails. **Default** intentionally has no actions, so an unmatched ticket stays in the Ticket Log and is not copied back into `support@`.

##### Step 6 — Send the requester acknowledgement

![Acknowledgement email close-up](screenshots/57-Flow-Step-06-Acknowledgement-Email.png)
*Screenshot 57 — Process and outcome:* After routing, **Send an email from a shared mailbox (V2) — ACKNOWLEDGEMENT** confirms receipt to the requester with the ticket subject, priority, assigned team, and AI summary. Placing it after the Switch means the acknowledgement can report the actual routing decision. In the successful run shown, this action completed in `0.2s`.

##### Complete design and successful end-to-end run

![Complete flow design](screenshots/16-Flow-Complete-Design.png)
*Screenshot 16 — Proof and purpose:* This is the complete design canvas, showing the trigger, AI prompt, JSON validation, SharePoint logging, Switch routing, team notification, and requester acknowledgement in sequence. It provides a visual architecture check that no stage is disconnected or duplicated.

![Successful end-to-end flow run](screenshots/51-Flow-Success-End-To-End.png)
*Screenshot 51 — Proof and purpose:* This is the successful end-to-end run after the credit and mapping corrections. Every main action shows a green completion mark, only the matching Switch case sent a team notification, the unmatched cases were skipped, and the acknowledgement completed last.

> **Screenshot gaps to capture for a future update:** the current archive does not contain separate parameter-panel captures for **Run a prompt**, **Parse JSON**, the **Switch** expression/case values, each team-notification email, or the acknowledgement email body configuration. Screenshots 52–57 therefore show those stages on the canvas/run history and should not be read as proof of the hidden parameter values.


---

## Validation & Performance Evidence

The validation evidence is presented in the order a reviewer would follow the tests: **Evelyn sends an internal request → Evelyn receives the response → Akinlawon sends an external request and receives the response → the receiving department mailbox is opened → the successful Power Automate run is shown**.

### 1. Evelyn sends the internal IT request

Evelyn Taylor sent an internal email to `support@` reporting that Outlook was down for the Finance team. This was the Critical internal test case: the message states that work has stopped, so the expected result was `Internal / IT / Critical`, routing to the IT queue, and an acknowledgement back to Evelyn.

![Evelyn sends internal outage email](screenshots/36-Test-Internal-Evelyn-Outage-Email.png)
*Screenshot 36 — Process and outcome:* Evelyn's **Sent Items** shows “Outlook down for Finance team” sent to Support at 6:59 PM: *“Finance team cannot receive email in Outlook. Work has stopped and we need urgent help.”* This is the original request that triggered the flow.

### 2. Evelyn receives the response

![Evelyn receives Critical acknowledgement](screenshots/59-Evelyn-Receives-Critical-Acknowledgement.png)
*Screenshot 59 — Process and outcome:* Evelyn's Inbox shows the acknowledgement received from Support at 7:23 PM for her “OUTLOOK DOWN” Critical test: `Priority: Critical`, `Assigned team: IT`, and *“Summary: The subject reports that Outlook is down.”* This confirms the requester received the routing decision back from the service desk. Her Inbox also lists the acknowledgement for the “Outlook down for Finance team” request directly below it. The browser address bar has been redacted because it contained the message ID.

### 3. Akinlawon sends an external request and receives the response

To test the customer path, Akinlawon sent a refund request from an external mailbox to `support@`. The expected result was `Customer / Billing / High`, routing to Billing Support, human review for the refund, and an acknowledgement back to the external sender.

![Akinlawon sends external refund email](screenshots/24-External-Customer-Refund-Email.png)
*Screenshot 24 — Process and outcome:* Akinlawon, acting as the external customer, sent “REFUND” to Support at 7:34 PM, explaining that a cancelled subscription had not been refunded. This proves the intake mailbox accepts and processes a request from outside the tenant, not only internal staff email.

![Akinlawon receives external acknowledgement](screenshots/25-External-Customer-Acknowledgement.png)
*Screenshot 25 — Process and outcome:* The external inbox received “We received your ticket - REFUND” from Support, showing `Priority: High`, `Assigned team: Billing`, the AI summary, and duplicate-email guidance. This confirms the requester was told the routing decision instead of being left without a response.

### 4. Open the receiving department mailbox

After the external test, I opened the Billing department's shared mailbox in Outlook to confirm the routed ticket arrived where the Billing team works.

![Billing Support shared mailbox notification](screenshots/27-Billing-Team-Shared-Mailbox-Notification.png)
*Screenshot 27 — Process and outcome:* The `billingsupport@` Inbox contains “New Billing ticket REFUND.” The opened notification shows `Priority: High`, `Category: Billing`, `AI Confidence: 0.98`, and `Human Review: True`, and directs the team to update the ticket in `AkinCloud Ticket Log`. This proves the Switch routed the ticket to the correct department queue. The earlier encrypted notification and later readable notification also show the lab Message Encryption behaviour documented in [errors-and-roadblocks/README.md](errors-and-roadblocks/README.md#6-encrypted-internal-bodies--customer-acknowledgements).

### 5. Flow test shows success

Finally, the Power Automate run history confirms the automation behind the mailbox evidence.

![Successful internal flow run](screenshots/22-Flow-Success-Internal-IT-Ticket.png)
*Screenshot 22 — Process and outcome:* “Your flow ran successfully.” The trigger, **Run a prompt**, **Parse JSON**, **Create item**, **Switch**, IT notification, and acknowledgement all completed; the HR, Marketing, Billing, and Security branches were skipped for Evelyn's IT ticket. This proves only the matching department was notified.

![Successful end-to-end flow run](screenshots/51-Flow-Success-End-To-End.png)
*Screenshot 51 — Process and outcome:* The later end-to-end rerun also completed successfully after the credit and mapping corrections, with the acknowledgement finishing last.

#### End-to-end runtime (internal IT `Critical` ticket)

From the live successful run in Screenshot 22:

| Action | Duration | Result |
|---|---|---|
| `When a new email arrives in a shared mailbox (V2)` | `0s` | Triggered |
| `Run a prompt` (`AkinCloud Ticket Classifier`) | `3s` | Classified `Internal / IT / Critical` |
| `Parse JSON` | `0s` | Schema validated |
| `Create item` (`AkinCloud Ticket Log`) | `0.7s` | Ticket logged |
| `Switch` (`Case` → IT Queue; Cases 2–5 skipped) | `0.8s` | Routed to `it@` (`0.6s`) |
| `Send an email from a shared mailbox (V2)` (Ack) | `0.2s` | Sent to requester |

Total observed run time was approximately `5.3s`.

### Ticket Log record and test results

Sample export: [AkinCloud-Ticket-Log-Export-Sanitized.csv](sample-data/AkinCloud-Ticket-Log-Export-Sanitized.csv)

| Ticket ID | Requester | Subject | Audience | Category | Priority | Team | Confidence | Summary |
|---|---|---|---|---|---|---|---|---|
| `AKC-TEST-001` | `evelyn.taylor@akincloud.onmicrosoft.com` | Outlook down for Finance team | Internal | IT | **Critical** | IT | `0.91` | Outlook is reported down for the Finance team. |
| `AKC-TEST-002` | `evelyn.taylor@akincloud.onmicrosoft.com` | OUTLOOK DOWN | Internal | IT | **Critical** | IT | `0.93` | The subject reports that Outlook is down. |
| `AKC-TEST-003` | `customer@example.com` | REFUND | Customer | Billing | **High** | Billing | `0.98` | Customer requests an update on a refund for a cancelled subscription. |
| `AKC-TEST-004` | `evelyn.taylor@akincloud.onmicrosoft.com` | OUTLOOK | Internal | General | **Low** | General Helpdesk | `0.42` | Protected message whose contents are not visible. |

![Ticket Log all messages](screenshots/23-Ticket-Log-All-Messages.png)
*Screenshot 23 — Proof and purpose:* This SharePoint view shows the ticket records created by the test emails in one system of record, including Evelyn's Critical IT tickets and the external Billing refund. It proves audience, category, priority, assigned team, and status are stored consistently for follow-up.

![Filter Ticket Log by priority](screenshots/26-Ticket-Log-Filter-By-Priority.png)
*Screenshot 26 — Proof and purpose:* Filtering `Priority = Critical` isolates Evelyn's two Outlook outage records. This demonstrates the operational benefit of structured priority values: a technician can surface urgent work immediately instead of scanning every email manually.

---

## Known Limitations & V2 Roadmap

A fuller, risk-ordered implementation plan with acceptance tests is in [FLOW-IMPROVEMENTS.md](FLOW-IMPROVEMENTS.md).

| Priority | Improvement | Why It Matters |
|---|---|---|
| **P1 (Bug Fix)** | Map SharePoint `Human Review` dynamically to AI `human_review` output (currently static `Yes`) | Ensures low-risk tickets aren't unnecessarily flagged for manual review. |
| **P1 (Threading)** | Switch acknowledgement & team follow-ups to **`Reply to email (V3)`** using `MessageId` / `ConversationId` and attach/link the **original email** | Keeps the full conversation inside a single thread instead of spawning detached emails. |
| **P1 (Encryption)** | Exclude `support@akincloud.onmicrosoft.com` from the lab Message Encryption transport rule | Ensures automated acknowledgements and team notifications arrive readable (see `AKC-TEST-004`). |
| **P2 (Team UI)** | Build a dedicated **Power Apps / web ticket console** on top of `AkinCloud Ticket Log` | Lets technicians filter, claim, reply, and close tickets without touching shared mailboxes directly. |
| **P2 (Automation)** | Add duplicate detection (`Internet Message ID` / `ConversationId`), Teams Critical alerts, Planner tasks, and priority-based SLA `Due Date` formulas | Eliminates duplicate ticket noise and enforces response SLAs (`Critical`/`High` vs. `Low`). |

---

## Errors & Roadblocks Encountered

To keep this project transparent and show the real troubleshooting behind the working build, **every error, root cause, and step used to fix it** is documented in its own dedicated README:

**→ [Read the full Errors & Roadblocks README](errors-and-roadblocks/README.md)**

| # | Roadblock | Status |
|---|---|---|
| 1 | AI Hub blocked — Dataverse database required | Resolved |
| 2 | Prompt save & XRM connection failed (E3 / Free licence) | Resolved |
| 3 | Flow failed — Missing Copilot / AI Builder runtime credits | Resolved |
| 4 | `625,000` Copilot Credits purchased, `0` allocated to environment | Resolved |
| 5 | `Create item` failed — `Subject` received `1,884` HTML chars (limit `255`) | Resolved |
| 6 | Message Encryption rule encrypting internal bodies & acknowledgements | Mitigation planned |
| 7 | `Human Review` field hardcoded to `True` for all tickets | Fix planned |
| 8 | Duplicate routing loop into `support@` (`Default` Switch branch) | Resolved |
 