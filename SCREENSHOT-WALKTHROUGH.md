# Screenshot Walkthrough

This walkthrough follows the build sequence and identifies what each screenshot confirms. Public screenshots contain redacted requester addresses and message IDs.

Related documents:

- [Project README](README.md)
- [Resolved and unresolved errors](errors-and-roadblocks/README.md)

---

## 1. Intake and queues

I created `support@akincloud.onmicrosoft.com` as the central intake address. IT, HR, and Marketing use existing Microsoft 365 Groups. Billing and Security use dedicated shared mailboxes.

| Step | Evidence | What the reviewer can verify |
|---|---|---|
| Create the intake mailbox | [Support Shared Mailbox Created](screenshots/01-Support-Shared-Mailbox-Created.png) | This confirms `support@akincloud.onmicrosoft.com` was created as the central shared mailbox. It gives internal users and external customers one address for all support requests and provides Power Automate with a single trigger source. |
| Create the Billing queue | [Billing Support Shared Mailbox](screenshots/02-Billing-Support-Shared-Mailbox.png) | This confirms `billingsupport@akincloud.onmicrosoft.com` was created as a dedicated shared mailbox. Requests classified as Billing can be delivered directly to the appropriate team rather than being left in the general support queue. |
| Create the Security queue | [Security Shared Mailbox](screenshots/03-Security-Shared-Mailbox.png) | This confirms `security@akincloud.onmicrosoft.com` was created as a separate escalation queue. Reports involving suspicious activity or security concerns can be isolated from routine support traffic and reviewed by the intended team. |

---

## 2. Ticket record

I created `AkinCloud Ticket Log` in the private IT SharePoint site, removed inherited public access, and kept it limited to the IT Owners and Members groups.

| Step | Evidence | What the reviewer can verify |
|---|---|---|
| Create the SharePoint list | [Ticket Log List Created](screenshots/04-Ticket-Log-List-Created.png) | This confirms `AkinCloud Ticket Log` was created inside the private IT SharePoint site. It provides a persistent system of record for the email data, AI classification, routing decision, and support status. |
| Apply unique permissions | [Ticket Log Unique Permissions](screenshots/05-Ticket-Log-Unique-Permissions.png) | This confirms the list stopped inheriting parent-site permissions and that `IT Visitors` was removed. The evidence shows the ticket record is restricted to authorized IT Owners and Members instead of broad SharePoint site readers. |
| Add ticket fields | [Ticket Log Columns](screenshots/06-Ticket-Log-Columns.png) | This confirms the field schema used by the flow. The list stores requester, subject, audience, category, priority, team, status, summary, confidence, human review, duplicate and SLA fields, message ID, and received date, making records auditable and filterable. |

The final field definitions are in [ticket-log-columns.md](schemas/ticket-log-columns.md).

---

## 3. Environment and AI prompt

AI Builder required Dataverse. The tenant initially had insufficient Dataverse and runtime AI capacity, so these conditions had to be corrected before prompt execution would work.

| Step | Evidence | Result |
|---|---|---|
| Check AI Hub before Dataverse setup | [AI Builder Dataverse Required](screenshots/07-AI-Builder-Dataverse-Required.png) | This captures the initial blocker: AI Hub could not create or run custom prompts because Dataverse had not been provisioned in the default environment. It identifies the dependency that had to be resolved before prompt development could continue. |
| Confirm AI Hub after setup | [AI Hub Prompts Available](screenshots/08-AI-Hub-Prompts-Available.png) | This confirms the environment was ready for custom prompts after Dataverse became available. Prompts and AI model options appeared in AI Hub, proving the blocker was resolved rather than bypassed. |
| Test a Critical IT scenario | [AI Prompt Test Critical IT](screenshots/09-AI-Prompt-Test-Critical-IT.png) | This test supplied a realistic Finance-team Outlook outage to the prompt. The result was Internal / IT / Critical, demonstrating that the configured rules recognize both the internal audience and severe business impact. |
| Add Premium licensing | [Power Automate Premium Trial Required](screenshots/10-Power-Automate-Premium-Trial-Required.png) | This shows the Power Automate Premium trial selected for the tenant. It enabled the Dataverse/Premium environment features needed to reconnect the shared-mailbox trigger and prompt action. |
| Review the saved prompt | [AI Prompt Full Configuration](screenshots/40-AI-Prompt-Full-Configuration.png) | This is the saved prompt implementation rather than a separate test. It shows the strict JSON fields, priority and category rules, sensitive-topic human-review requirement, and Subject/Body inputs that the flow relies on. |
| Review prompt inputs and test | [AI Prompt Inputs And Critical Test](screenshots/41-AI-Prompt-Inputs-And-Critical-Test.png) | This confirms Subject and Body were configured as explicit prompt inputs and that a Critical Outlook test was run through that interface. It establishes how live email values will be supplied by Power Automate. |
| Test missing input | [AI Prompt Empty Input Safety Test](screenshots/28-AI-Prompt-Empty-Input-Safety-Test.png) | This negative test confirms that empty prompt inputs do not produce an unsafe arbitrary routing decision. The prompt returns General / Low / General Helpdesk, low confidence, and human review for manual handling. |

The expected JSON structure is defined in [ai-classifier-schema.json](schemas/ai-classifier-schema.json).

---

## 4. Flow build

I named the flow `AkinCloud AI Ticket Triage` and built it in this order:

1. Trigger on a new email in `support@`.
2. Run the AI classifier.
3. Parse and validate the JSON response.
4. Create a SharePoint Ticket Log item.
5. Route using the parsed team value.
6. Notify the assigned team.
7. Send the requester an acknowledgement.

| Build step | Evidence | Result |
|---|---|---|
| 1. Add the shared-mailbox trigger | [Flow Trigger Connected](screenshots/11-Flow-Trigger-Connected.png) | Shows **When a new email arrives in a shared mailbox (V2)**, the Inbox folder, and the Office 365 Outlook connection. The filled mailbox address is not visible in this capture. |
| 1a. Mail arrives, then classification starts | [Flow Step 01 Mail Arrives Trigger](screenshots/52-Flow-Step-01-Mail-Arrives-Trigger.png) | Close-up crop of the complete flow design showing the trigger connected directly to **Run a prompt**, so each new intake email starts classification automatically. |
| 2. Create the custom prompt | [Flow Step 02 Create Prompt In AI Hub](screenshots/53-Flow-Step-02-Create-Prompt-In-AI-Hub.png) | Close-up crop of AI Hub showing **AI hub → Prompts**, where the custom `AkinCloud Ticket Classifier` prompt was created. |
| 2a. Configure and test prompt inputs | [AI Prompt Inputs And Critical Test](screenshots/41-AI-Prompt-Inputs-And-Critical-Test.png) | Shows the separate Subject and Body inputs and a Critical IT test returning structured JSON. |
| 3. Run the prompt and parse JSON | [Flow Step 03 Run Prompt And Parse JSON](screenshots/54-Flow-Step-03-Run-Prompt-And-Parse-JSON.png) | Close-up crop of the successful run showing the trigger, **Run a prompt** (`3s`), **Parse JSON** (`0s`), and **Create item** (`0.7s`) completing in sequence. |
| 4. Create the Ticket Log item | [Flow Step 04 Create Item Ticket Log](screenshots/55-Flow-Step-04-Create-Item-Ticket-Log.png) | Close-up crop of the Create item mappings showing the SharePoint site/list and field mappings. It also preserves the earlier Subject-mapped-to-Body roadblock. |
| 5. Route by assigned team | [Flow Step 05 Switch Team Routing](screenshots/56-Flow-Step-05-Switch-Team-Routing.png) | Close-up crop of the successful run showing the five Switch cases, the skipped non-matching branches, and the no-action Default branch. |
| 6. Send the acknowledgement | [Flow Step 06 Acknowledgement Email](screenshots/57-Flow-Step-06-Acknowledgement-Email.png) | Close-up crop of the successful run showing the final shared-mailbox acknowledgement action completing in `0.2s`. |
| Review the complete canvas | [Flow Complete Design](screenshots/16-Flow-Complete-Design.png) | Provides the complete trigger-to-acknowledgement design in one view. |
| Confirm the successful run | [Flow Success End To End](screenshots/51-Flow-Success-End-To-End.png) | Shows every main action completed, only the matching Switch case notified, and the acknowledgement sent last. |

The flow close-ups are crops of existing evidence, not separate parameter-panel captures. The archive still needs dedicated captures of the **Run a prompt**, **Parse JSON**, **Switch**, team-notification, and acknowledgement parameter panels if those hidden values need to be proven visually.

The `Default` Switch branch has no actions. Unmatched tickets remain in the Ticket Log and receive an acknowledgement, but the flow does not send a copy back into `support@`.

---

## 5. Licensing and credit setup

Power Automate Premium enabled the flow connectors, but it did not provide enough runtime AI capacity.

| Observation | Evidence | Resolution |
|---|---|---|
| Prompt save/XRM connection failure | [Error Prompt Save Failed](screenshots/29-Error-Prompt-Save-Failed.png), [Error XRM Connection Support Mailbox](screenshots/30-Error-XRM-Connection-Support-Mailbox.png), [Error XRM Connection Invalid Name](screenshots/31-Error-XRM-Connection-Invalid-Name.png) | These screenshots show prompt-save and shared-mailbox connection errors that occurred before the environment was ready. Repeated connection names showed that this was a capacity issue rather than a mailbox-name or trigger syntax issue. |
| Dataverse capacity was empty | [RootCause Dataverse Capacity Zero](screenshots/32-RootCause-Dataverse-Capacity-Zero.png) | This confirms the default environment had no allocated Dataverse database capacity. Dataverse provisioning/licensing was therefore completed before the AI prompt and premium trigger could initialize. |
| The tenant initially had E3 and Free licences | [RootCause E3 Free Licences Only](screenshots/33-RootCause-E3-Free-Licences-Only.png) | This confirms the first license state included Microsoft 365 E3 and Power Automate Free, not the premium runtime needed for the lab flow. A Power Automate Premium trial was used to address that gap. |
| Copilot Studio runtime credits were missing | [Flow Failed Missing AI Credits](screenshots/17-Flow-Failed-Missing-AI-Credits.png), [Error Flow Run History Failed](screenshots/37-Error-Flow-Run-History-Failed.png) | These records show the live flow was attempting to run the AI prompt but the environment had no usable Copilot/AI Builder runtime capacity. The problem is separate from the Premium connectors used to build the flow. |
| 625,000 tenant credits were not assigned | [RootCause Credits 625k Unassigned](screenshots/38-RootCause-Credits-625k-Unassigned.png) | This confirms credits were purchased at tenant level but assigned `0` to the AkinCloud environment. The evidence distinguishes available tenant capacity from the capacity available to this flow. |
| 20,000 credits were assigned to the lab environment | [Copilot Credits Allocated 20000](screenshots/19-Copilot-Credits-Allocated-20000.png) | This confirms a controlled 20,000-credit allocation to `AkinCloud (default)` and that pay-as-you-go billing remained disabled, limiting test spend while supporting runtime validation. |
| Trial/licensing evidence | [Copilot Studio Trial Licence Added](screenshots/18-Copilot-Studio-Trial-Licence-Added.png), [Power Automate Trial Cancellation Date](screenshots/42-Power-Automate-Trial-Cancellation-Date.png) | These screenshots document the Copilot Studio and Premium trial state. They provide the renewal and cancellation dates needed to prevent unintended continuation of paid lab licences. |

Full troubleshooting is recorded in [errors-and-roadblocks/README.md](errors-and-roadblocks/README.md).

---

## 6. Field-mapping failures

Two mapping defects required correction before the flow could be considered reliable:

1. The SharePoint `Human Review` column was hardcoded to `Yes` instead of using the parsed boolean. [RootCause Human Review Hardcoded Yes](screenshots/35-RootCause-Human-Review-Hardcoded-Yes.png) shows the static value in the `Create item` action. This caused low-risk test tickets to appear as requiring manual review even when the AI returned `false`.
2. The SharePoint `Subject` column was mapped to the email body instead of the trigger Subject field. [Flow AI Success Create Item Subject Too Long](screenshots/21-Flow-AI-Success-Create-Item-Subject-Too-Long.png) shows that the AI and JSON actions succeeded while SharePoint rejected 1,884 characters against a 255-character limit. [RootCause Subject Mapped To Body](screenshots/39-RootCause-Subject-Mapped-To-Body.png) identifies the incorrect dynamic Body mapping.

The correction is to map the trigger Subject field and the parsed `human_review` boolean, then retest Critical, Billing, and low-risk General tickets. Both issues are in the flow configuration and do not indicate a failure in the classifier or the SharePoint list itself.

---

## 7. End-to-end tests

The tests are ordered as a reviewer would follow them: Evelyn sends, Evelyn receives, Akinlawon sends and receives, the department mailbox is opened, then the successful flow run is shown.

### 1. Evelyn sends the internal IT request

| Evidence | Reviewer check |
|---|---|
| [Test Internal Evelyn Outage Email](screenshots/36-Test-Internal-Evelyn-Outage-Email.png) | Evelyn's Sent Items shows “Outlook down for Finance team” sent to Support. The message states Finance cannot receive Outlook email and work has stopped, giving the classifier a realistic Critical IT scenario. |

### 2. Evelyn receives the response

| Evidence | Reviewer check |
|---|---|
| [Evelyn Receives Critical Acknowledgement](screenshots/59-Evelyn-Receives-Critical-Acknowledgement.png) | Evelyn's Inbox shows the Support acknowledgement for “OUTLOOK DOWN” at 7:23 PM, with Critical priority, IT assignment, and the AI summary. The Finance-team acknowledgement is also listed directly below it. The browser address bar is redacted because it contained the message ID. |

### 3. Akinlawon sends an external request and receives the response

| Evidence | Reviewer check |
|---|---|
| [External Customer Refund Email](screenshots/24-External-Customer-Refund-Email.png) | Akinlawon, acting as an external customer, sends the “REFUND” request to Support. |
| [External Customer Acknowledgement](screenshots/25-External-Customer-Acknowledgement.png) | The external inbox receives the acknowledgement showing High priority, Billing assignment, the AI summary, and duplicate-email guidance. |

### 4. Open the receiving department mailbox

| Evidence | Reviewer check |
|---|---|
| [Billing Team Shared Mailbox Notification](screenshots/27-Billing-Team-Shared-Mailbox-Notification.png) | The `billingsupport@` shared mailbox Inbox contains “New Billing ticket REFUND,” with High priority, Billing category, `0.98` confidence, and human review enabled. |

### 5. Flow test shows success

| Evidence | Reviewer check |
|---|---|
| [Flow Success Internal IT Ticket](screenshots/22-Flow-Success-Internal-IT-Ticket.png) | The run history confirms the trigger, classifier, JSON parser, SharePoint create action, IT Switch branch, and acknowledgement completed successfully in approximately 5.3 seconds. |
| [Flow Success End To End](screenshots/51-Flow-Success-End-To-End.png) | The later rerun after credit and mapping corrections also completed end to end. |
| [Ticket Log All Messages](screenshots/23-Ticket-Log-All-Messages.png) | The Ticket Log stores Evelyn's Critical IT records and the external Billing refund with consistent audience, category, priority, team, and status fields. |
| [Ticket Log Filter By Priority](screenshots/26-Ticket-Log-Filter-By-Priority.png) | Filtering by Critical priority isolates Evelyn's urgent Outlook outage records. |

### Remaining cases

I tested the empty-input fallback and reviewed the stored test records. Encryption also affects internal protected-message bodies, and the known hardcoded Human Review value is not yet fully resolved.

- [Flow Resubmitted After Credits](screenshots/20-Flow-Resubmitted-After-Credits.png) shows the flow being resubmitted after runtime capacity was assigned, separating an environment-credit issue from a flow-logic issue.
- [Copilot Credits Purchased But Unassigned](screenshots/49-Copilot-Credits-Purchased-But-Unassigned.png) shows the tenant purchased 625,000 credits but had assigned none to the AkinCloud environment.
- [Copilot Credits Allocated To Environment](screenshots/50-Copilot-Credits-Allocated-To-Environment.png) shows 20,000 credits allocated to the lab environment with pay-as-you-go left disabled.
