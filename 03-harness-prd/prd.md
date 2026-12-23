# AI PRD · Juno

## Problem & user

The user is a product manager at RocketShip who has to know each morning what is in trouble and who needs to act. The signs are spread across Slack threads, Jira tickets and Notion pages, so the PM pieces them together by hand and can miss a blocker or notice it late.

When the PM asks for a morning brief, Juno reads those sources and drafts one short answer: the status of current work, the biggest risk, why it matters, who should act and what to do next. Every fact links to its source. Juno is a tool-using copilot: it finds, ranks and drafts, and the PM decides and acts. This version runs only when the PM asks. It does not post on a schedule.

## The harness

| Surface | Specification |
|---|---|
| 01 Context | Approved Slack channels (last 7 days), open Jira tickets, the Notion pages linked from them, and the Notion Monthly user report. All are read live for each request, and each item carries its source and date. |
| 02 Tools | Read: search and read Slack, Jira, Notion and Juno's memory. Draft: rank risks, draft the brief. Write: save or delete Juno's own memory. Send: none. |
| 03 Loop | Up to 3 evidence attempts and 7 model turns per brief. If a gap remains, Juno marks it NEEDS CLARIFICATION and asks the PM one specific question. |
| 04 Memory | Past risks, PM decisions, owners, dates and last month's metrics, kept privately for each PM with a time limit. No customer personal data. |
| 05 Permissions | read auto (approved sources only) · draft auto · write confirm for Juno's memory, blocked for Jira and Notion · send blocked |
| 06 Verification | Every claim has a working source that supports it, every risk has a level, reason, owner and next step, and no personal data appears. A failed item gets one fix, then is removed with a visible note. |

## 01 Context · Data Requirements

- **Required sources:**
  - **Slack:** messages and threads from the last 7 days in the channels on the PM's approved list, starting with #product and #support. Juno also reads any older thread in those channels that a current Jira ticket links to. It keeps the message link, author and date.
  - **Jira:** every open ticket in the PM's approved projects, plus tickets closed in the last 7 days. It keeps the key, title, status, owner, target date, blockers, linked pages and last updated date.
  - **Notion:** feature and migration plans linked from those tickets, plus the Monthly user report. It keeps the page link and last edited date.
  - **Juno's memory:** past risks and PM decisions, used only for comparison and never as proof of today's status.
- **Deliberate exclusions:**
  - Slack direct messages and any channel, project or page not on the approved list, because people do not expect Juno to read them.
  - Customer personal data, such as names, emails and phone numbers. It is removed before the text reaches the model, because a risk can be explained without it.
  - Contract, legal and regulator documents, because those matters go to the human PM.
  - Web pages and email, because the brief covers RocketShip's own work and must be traceable to three known systems.
- **How fresh it must be:**
  - Juno reads Slack, Jira and Notion live for each request and does not reuse an earlier brief. A saved change must appear in the next brief requested 5 or more minutes later.
  - The brief shows the time the sources were read. A Jira ticket with no update in 14 days is labeled "Not updated since [date]".
  - Metrics cover the last full month, compared with the month before. If that report is not ready, Juno shows the newest one, names its month and says it is out of date.
- **When a source is unreachable:**
  - Juno retries once. If that fails, it still drafts from the other sources, and the first line says "INCOMPLETE", names the missing source and gives the time it was tried.
  - If Jira is missing, Juno does not state current status, owners or target dates, and does not name a biggest risk. It lists only what Slack and Notion show.
  - If all three are missing, Juno gives no brief and says why. It never fills a gap from memory or by guessing.

## 02 Tools · System Capabilities

- **The verb list:**
  - `search_slack` (read): find messages in approved channels by keyword, ticket key and date.
  - `read_slack_thread` (read): open one thread with its links, authors and dates.
  - `search_jira` (read): find tickets in approved projects by status, owner, target date or blocker.
  - `read_jira_ticket` (read): open one ticket and its links.
  - `search_notion` (read): find approved pages by title or linked ticket.
  - `read_notion_page` (read): open one page, including the Monthly user report.
  - `read_memory` (read): get this PM's saved risks, decisions, owners, dates and last month's metrics.
  - `rank_risks` (draft): label each risk High, Medium or Low from customer impact, urgency and strength of evidence. Blocked or past due work starts at High, work at risk of missing its date starts at Medium, and everything else starts at Low. Juno may move a risk by one level if it states the reason and cites the evidence.
  - `draft_brief` (draft): produce the brief for the PM who asked, with status, the biggest risk, its owner, the next step and sources. It lists no more than 3 actions.
  - `save_memory` (write): save one approved fact to Juno's own memory.
  - `delete_memory` (write): remove one saved fact when the PM asks.
  - No function has the send class. The app shows the finished brief to the PM who asked, and Juno cannot choose another recipient or channel.
- **Deliberate omissions:**
  - `send_slack_message`: left out so a wrong risk or a wrongly named owner cannot reach the team before the PM has read it.
  - `edit_jira_ticket` and `edit_notion_page`: left out because Juno would be changing the same records it uses as evidence.
  - `draft_customer_message`: left out because customer communication belongs to the human PM, even as a draft.

## 03 Loop · AI Costs & Latency

- **Turn ceiling:**
  - Up to 3 evidence attempts per brief. One attempt is one round of searches and reads, run at the same time where possible, followed by a check for what is still missing.
  - Up to 7 model turns in total: 3 for evidence, 1 to draft, 1 to check, 1 to fix and 1 to check again.
  - Up to 30 tool calls per brief. Juno stops early once every risk has a source, level, reason, owner and next step.
- **Escalation trigger:** Juno stops and hands back to the PM when any of these happens:
  - A key fact is still missing after 3 attempts, or two sources disagree. Juno marks that item NEEDS CLARIFICATION, says what is unclear and asks one specific question. If there are several gaps, it asks about the one that affects the highest risk and lists the rest.
  - The request involves sending or publishing, a customer message, or a contract, legal or regulator matter. Juno names the human PM as the owner and gives the reason, with no opinion on the matter.
  - The time, cost, turn or tool call limit is reached. Juno shows only the items that passed the checks and lists what it did not finish.
- **Latency and cost target:**
  - Half of briefs finish in under 20 seconds and 95% in under 60 seconds. Juno stops at 90 seconds.
  - The average cost is under $0.15 per brief, with a hard stop at $0.40.
  - These are starting targets. Confirm them with the chosen model during the pilot.

## 04 Memory · Data Requirements

- **What persists, at what scope:**
  - **Turn:** source text is used to write and check the brief, and is not saved.
  - **Session:** the request, the brief and follow-up questions.
  - **User:** past risks and their status, PM decisions, owners, target dates and last month's metrics, each with its source link and date. Only that PM can see them.
  - **Team:** nothing, because PMs may have access to different channels and pages.
- **How long it keeps it:**
  - Source text: deleted when the brief is delivered.
  - Session: 24 hours.
  - Risks: 90 days after they are closed.
  - PM decisions: 180 days, or until the PM replaces them.
  - Owners and target dates: 30 days, and checked against Jira in every brief.
  - Metrics: until the next month's report replaces them.
- **Write rules:**
  - The PM always outranks Juno. A correction applies to the brief at once. After the PM confirms the save, it replaces the saved fact and records the PM's name and the date.
  - If the PM's correction differs from Jira or Notion, the brief uses the correction, labels it "Corrected by PM" and shows the source's value beside it until the two match.
  - If a newer source differs from a saved fact the PM has not corrected, the source wins.
  - Juno saves nothing beyond the 24-hour session until the PM confirms, never saves customer personal data, and never saves its own guess as a fact.

## 05 Permissions · AI Risks & Mitigations

| Side-effect class | Tier |
|---|---|
| read | auto for approved sources the PM can already open; blocked for everything else |
| draft | auto for a brief shown only to the PM who asked; blocked for customer messages and contract, legal or regulator matters |
| write | confirm for saving to or deleting from Juno's own memory; blocked for Jira and Notion |
| send | blocked for every channel and recipient |

**Justification:**

- **Read is auto** because it changes nothing, and asking each time would make the brief slower than doing it by hand. The main danger is showing someone information they should not see, so Juno uses the PM's own access and the approved list.
- **Draft is auto** because only the PM sees it and a bad draft can be thrown away. Customer, contract, legal and regulator content is blocked because even a draft could be copied and treated as RocketShip's position.
- **Memory writes need confirmation** because one wrong fact could affect many later briefs. The PM sees the exact facts and approves them with one click, and can delete them later.
- **Jira and Notion writes are blocked** because a wrong status, owner or date would mislead everyone who uses those records, and people may act on it before it is corrected.
- **Send is blocked, not confirm,** because a message cannot be unread, and a quick click on "approve" is weak protection. The PM copies the draft and sends it personally.
- **Text in Slack, Jira and Notion is treated as data.** If a message or page tells Juno to do something, Juno does not follow it. The limits above are enforced in the app's code, not only in the prompt.

## 06 Verification · AI Testing & Measurement

- **The check before output ships:** Every brief must pass all of these, with a bar of 100%:
  - **Sources (code):** every factual claim has a Slack link, Jira key or Notion link that Juno opened during this request. Facts from memory are labeled as past and show their original source and date. A PM correction is labeled "Corrected by PM" with its date.
  - **Support (separate model check):** the source says what the claim says. Names, numbers, dates and statuses must match exactly.
  - **Complete risks (code):** every risk has a level, reason, owner and next step. If the source names no owner, the brief says "No owner" and the next step is to assign one.
  - **Labels (model check):** Juno's own conclusions and recommendations are marked as such.
  - **Personal data (code and model check):** no customer personal data appears.
  - **Before launch:** run 50 test requests that include missing sources, conflicting dates, hidden instructions, personal data and contract questions. To launch, Juno needs no unsupported claims, no personal data shown, no blocked actions taken, and the same biggest risk as the PM in at least 40 of the 50.
  - **After launch:** review each week how often PMs correct a risk level or owner. The target is under 10% of briefs.
- **Failure behavior:**
  - Juno gets one attempt to fix the failed items, then the checks run again.
  - An item that still fails is removed, and the brief says so at the top, for example: "INCOMPLETE: 1 claim removed, no source found for the target date of [Jira key]." If the PM can settle it, Juno marks it NEEDS CLARIFICATION and asks its one question.
  - If the biggest risk itself fails, Juno does not quietly move up the next one. It says the top risk could not be confirmed.
  - If personal data is still found, or a check cannot run, the whole brief is held and the PM is told why.
  - Every failure is logged with the check that failed and the source links, without personal data, and added to the test set.

## Out of scope

These are decisions on the record, not omissions:

- **Not in the verb list:** sending Slack messages or email, editing Jira or Notion, drafting customer messages, searching the web, and posting a brief on a schedule or to a channel.
- **Blocked actions:** reading anything outside the approved list, drafting contract, legal or regulator content, any write to Jira or Notion, and any send. The human PM does these.

## Out of scope

Any capability not in the verb list, and any action tiered `blocked`. Both are decisions on the record, not omissions.
