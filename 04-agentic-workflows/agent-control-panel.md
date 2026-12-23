# Agent Control Panel · Juno

> Module 4 · Decide When an Agent Acts on Its Own. Made with the Module 4 Lab Guide.

## Agent Plan

**Autonomy level:** 1 Function-Calling (assisted autonomy)

**Why this level:** When the PM asks for a brief, Juno needs to search Slack, Jira and Notion, rank the risks and draft the brief, while the PM reviews it and decides what to send.

**Loop shape:** ReAct

**Failure modes to watch:** Silent Failures, Partial Completion, Latency Tax

## Control Panel

**Stop condition:** Stop when every risk has a source, level, reason, owner and next step, or after 3 attempts or 90 seconds. Then hand back to the PM with a list of what is missing.

**Tool output shape:** Every tool call returns the same five fields: status (success or failure), data, source link, last updated date and error message. An empty result is labeled "no results", never left blank.

**Confidence threshold:** Every tool call returns the same five fields: status (success or failure), data, source link, last updated date and error message. An empty result is labeled "no results", never left blank.

**North Star:** Show the PM the biggest risk today, who should act and what to do next, with every claim linked to Slack, Jira or Notion.

## Test Cases

### Silent Failures

**Situation:** Jira still says online invoicing is on track, but a newer Slack thread says the payment company has not approved the account. Juno reports it as on track, and no error appears.

**What should happen:** Juno shows both statuses with their dates, marks the item NEEDS CLARIFICATION and asks the PM one specific question.

**Result:** It went as it should.

**PRD section to tighten:** Test case	What happened	Went as it should	PRD section to tighten
Silent Failures	Showed both statuses and asked one question	Yes	06 Verification

### Partial Completion

**Situation:** Juno reads Jira and Notion, but Slack can't be reached, so the brief is missing the thread that explains why online invoicing is blocked.

**What should happen:** Juno retries Slack once, then starts the brief with INCOMPLETE, names Slack as the missing source, gives the time it tried and does not guess what Slack said.

**Result:** It went as it should.

**PRD section to tighten:** Test case	What happened	Went as it should	PRD section to tighten
Partial Completion	Retried once, then marked the brief INCOMPLETE	Yes	01 Context

### Latency Tax

**Situation:** The PM asks for a brief just before a meeting, but Slack, Jira and Notion all respond slowly and Juno is still searching after 90 seconds.

**What should happen:** Juno stops at 90 seconds, shows only the items that passed its checks and lists what it did not finish.

**Result:** It did not go as it should.

**PRD section to tighten:** Test case	What happened	Went as it should	PRD section to tighten
Latency Tax	Stopped at 90 seconds with nothing checked to show	No	03 Loop
