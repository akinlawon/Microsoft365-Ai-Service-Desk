# SharePoint Ticket Log Schema (`AkinCloud Ticket Log`)

Hosted inside the private **IT** SharePoint site with broken permission inheritance (`IT Visitors` removed; `IT Owners` = Full Control; `IT Members` = Edit).

| Column | Type | Purpose / Values |
|---|---|---|
| `Title` | Single line of text | Mirror of email subject for SharePoint list title |
| `Ticket ID` | Single line of text | Unique tracking reference (e.g., `AKC-TEST-001`) |
| `Requester` | Single line of text | Sender email address (redacted in public CSV exports) |
| `Subject` | Single line of text (max `255` chars) | Trigger `Subject` field (never mapped from HTML `Body`) |
| `Audience` | Choice | `Internal`, `Customer` |
| `Category` | Choice | `IT`, `HR`, `Marketing`, `Billing`, `Technical`, `Account`, `Complaint`, `Security`, `General` |
| `Priority` | Choice | `Critical`, `High`, `Medium`, `Low` |
| `Assigned Team` | Choice | `IT`, `HR`, `Marketing`, `Billing`, `Security`, `Support`, `General Helpdesk` |
| `Status` | Choice | `New`, `Assigned`, `In Progress`, `Resolved`, `Closed` |
| `Summary` | Multiple lines of text | One-sentence AI-generated issue summary |
| `SLA Due` | Date and Time | Planned phase: calculated target response deadline by priority |
| `Duplicate Count` | Number | Planned phase: incremented when matching `Internet Message ID` / `ConversationId` arrives |
| `AI Confidence` | Number (`0.00–1.00`) | Model confidence score (`< 0.70` triggers `human_review = true`) |
| `Human Review` | Yes/No | Flags security, payment, refund, legal, account change, or low-confidence items *(fix pending: replace hardcoded `Yes` with dynamic `human_review`)* |
| `Internet Message ID` | Single line of text | Message identifier reserved for duplicate detection & threading (`Reply to email (V3)`) |
| `Received Date` | Date and Time | Timestamp email arrived in `support@akincloud.onmicrosoft.com` |
