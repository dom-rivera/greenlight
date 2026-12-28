<p align="center"><img src="assets/icon.png" width="140" alt="Greenlight icon"></p>

<h1 align="center">Greenlight</h1>

<p align="center">
  <img src="https://img.shields.io/badge/Level-Intermediate-F2A900?style=for-the-badge" alt="Level: Intermediate">
  <img src="https://img.shields.io/badge/Power%20Automate-Cloud%20flows-0066FF?style=for-the-badge&logo=powerautomate&logoColor=white" alt="Power Automate cloud flows">
  <img src="https://img.shields.io/badge/Status-Live-2EA44F?style=for-the-badge" alt="Status: Live">
</p>

**Real-time Teams alerts for business offer approvals, built with Power Automate and managed with Scrum principles.**

Greenlight watches the team's approval emails in Outlook. It tells a Microsoft Teams group chat when an offer is sent for approval, when an approver replies, and when nobody has replied after 24 hours.

> Built for an HR offers team that sends business offer approvals from a ServiceNow-based portal (called the Service Portal here). It covers Singapore and Malaysia, and is designed to take on more countries.

---

## The problem

An approver approved an offer, and nobody on the team knew for **four days**. A recruiter had to chase the team before anyone acted.

- The approval emails had the team's distribution list in CC, but neither the request nor the reply reached the team. The reply was visible only in the portal.
- Emails to the distribution list were hit or miss, while emails to people by name arrived.
- One offer can need several levels of approval, each with different approvers.

## The solution

Two Power Automate cloud flows that read the flow owner's mailbox. They use only the standard Outlook and Teams connectors.

| Event | Flow | Teams message |
|---|---|---|
| A request is sent to a listed approver | 2 | **Offer sent for business approval** |
| An approver on the **To** line replies | 1 | **Business offer reply**: Looks approved or Needs review, with the approval level |
| Straight after that reply | 1 | **Reminders stopped for this request** |
| 24 hours pass with no reply from anyone asked | 2 | **Reminder**, once |

```mermaid
flowchart TD
    E[Email arrives in<br/>'Business Offer Approvals' folder] --> A{Flow 1:<br/>from a listed approver?}
    E --> B{Flow 2:<br/>new request to a listed approver?}

    A -- No --> X1[Ignore]
    A -- Yes --> T{Was the request sent<br/>To this person?}
    T -- No, CC only --> X2[Ignore]
    T -- Yes --> R[Post: Business offer reply<br/>with label and approval level]
    R --> S[Post: Reminders stopped]

    B -- No --> X3[Ignore]
    B -- Yes --> P[Post: Offer sent for<br/>business approval]
    P --> W[Wait 24 hours]
    W --> C{Has anyone on the<br/>To line replied?}
    C -- Yes --> X4[End]
    C -- No --> M[Post: Reminder]
```

Example alert:

```
Business offer reply: Looks approved
Approval level: 1
Approver: approver.a@company.com
Offer: Re: [Offer Approval] Candidate - Job title
Received: Thu 24 Dec 2026, 1:24 PM
```

## Documentation

| Page | What it covers |
|---|---|
| [`docs/scenarios.md`](docs/scenarios.md) | When you do and don't get a notification |
| [`docs/build-guide.md`](docs/build-guide.md) | Building and testing both flows, step by step |
| [`docs/expressions.md`](docs/expressions.md) | Every expression, with the reason for it |
| [`docs/maintenance.md`](docs/maintenance.md) | Changes, troubleshooting and known limits |
| [`docs/product.md`](docs/product.md) | Vision, Product Goal, backlog and Sprint 1 |
| [`CHANGELOG.md`](CHANGELOG.md) | Version history |

## Key design decisions

- **CC the flow owner by name.** The distribution list was unreliable, so the flows don't depend on it.
- **Only the To line decides.** Approvers are often in CC on each other's requests. Greenlight looks up the original request to see who was asked.
- **Match by conversation, not subject.** Requests for different approval levels share the same subject.
- **When in doubt, "Needs review".** Questions, conditions and negatives are never labelled as approved.
- **Two flows.** Reply alerts keep working even if the reminder flow has a problem.
- **No extra data store.** The mailbox is the only source, so no candidate data is copied into a list or database.

## Challenges and fixes

| Problem | Fix |
|---|---|
| A real approver wrote "Pls go ahead", which the first design would have labelled Needs review | The label now also recognises "go ahead" and "proceed" |
| In testing, requests posted but replies never did. The Outlook rule had a From condition, so it moved only the portal's emails | The rule now uses the subject as its only condition, so replies are moved too |
| Approvers in CC would have triggered alerts and stopped reminders | Both flows check who was on the request's To line |
| Sending the same request again would have raised the approval level | The level counts different recipients, not emails |
| Addresses were repeated in several expressions | Each flow keeps them in two lists at the top |

## Status

**Live since 28 December 2026.** An end-to-end test from the real portal passed that day: the sent message, the reply alert and the "reminders stopped" message each posted within about two minutes.

Still to be confirmed on live cases: the 24-hour reminder and the rule that ignores approvers in CC. Results from real approvals will be added here.

## Tech stack

Power Automate (cloud flows, new designer) · Office 365 Outlook connector · Microsoft Teams connector · Workflow Definition Language expressions

## Skills demonstrated

Product ownership (vision, Product Goal, ordered backlog, Definition of Done) · Requirements gathering · Workflow automation design · Power Automate expressions · Privacy-by-design · Scenario testing · Documentation

## Related project

[Attachment Radar](https://github.com/dom-rivera/attachment-radar) alerts the team when candidates return signed offer documents. Greenlight builds on the same pattern.

---

*Company names, email addresses, email subjects and candidate details have been removed or replaced with placeholders.*
