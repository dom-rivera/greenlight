# Product notes

Greenlight is a one-person project that applies Scrum principles: one person is Product Owner and Developer, and teammates and recruiters are the stakeholders.

## Vision

The offers team never misses or chases a business offer approval, because every response reaches the team as it happens.

## Problem and evidence

An approval went unnoticed for four calendar days (two working days), until a recruiter raised it.

| Observed | Still an assumption |
|---|---|
| The request and the reply never reached the team | The distribution list is the cause |
| The reply was visible in the portal | Faster alerts will speed up offers |
| Emails to people by name have always arrived | |

This is one incident, not an average. There was no record of earlier misses.

## Product Goal

Every approver reply to a Singapore business offer appears in the team's Teams chat within minutes, without anyone checking the portal.

## Measures

- Replies in the portal compared with alerts posted
- Minutes from reply to alert
- Times a recruiter had to chase the team (target: 0)

## Product Backlog

Ordered with MoSCoW: **Must**, **Should**, **Could**, and **Won't, for now**.

| Order | Item | Priority | Why | Status on 1 Jan 2027 |
|---|---|---|---|---|
| 1 | Alert when an approver replies | **Must** | Solves the problem that started this | Live, waiting for the first real approval |
| 2 | Ignore anything that isn't a decision | **Must** | Too many alerts and people stop reading them | Live, waiting for the first real approval |
| 3 | CC the flow owner by name | **Must** | Without it, Greenlight sees nothing | Agreed with the team |
| 4 | Alert when an offer is sent | **Should** | Proves Greenlight saw the request | Live, waiting for the first real approval |
| 5 | "Looks approved" or "Needs review" label | **Should** | Saves time, but the email still has the answer | Live, waiting for the first real approval |
| 6 | Add a co-owner | **Should** | The flows depend on one person | To do |
| 7 | Find out why the distribution list misses emails | **Should** | It is the underlying problem, and could affect other emails | To do |
| 8 | Add Malaysia | **Should** | Same need, small effort | Approvers added, waiting for the first request |
| 9 | One reminder after 24 hours | **Could** | Approvers usually reply sooner | Live, still to be tested |
| 10 | Use a shared mailbox | **Could** | Removes the dependence on one person's mailbox | Not started |
| 11 | Show the country, skip weekends | **Could** | Wait for the team to ask | Not started |
| 12 | "All levels approved" message | **Won't, for now** | The number of levels isn't known in advance | Not planned |

## Roadmap

| Now (Sprint 1) | Next | Later |
|---|---|---|
| Prove the alerts with a real approval | Find out why the distribution list misses emails | Use a shared mailbox |
| Test "Needs review", the CC rule and the reminder | Confirm Malaysia with its first request | Show the country and skip weekends, if the team asks |
| Add a co-owner | Act on Sprint Review feedback | Revisit the "All levels approved" message |

## Stakeholder map

| Stakeholder | Interest | Influence | Engagement |
|---|---|---|---|
| Offers team | High | High | Told about testing and go-live, and agreed to the CC rule |
| Recruiters | High | Medium | One raised the missed approval. Next: a written update that asks for feedback |
| Approvers | Low | High | No change to how they reply, by design |
| IT and portal admins | Low | Medium | Not contacted yet. Needed for the distribution list issue |

## Definition of Done

- Tested with an approval, a decline, a question and an auto-reply
- No pay or candidate details beyond what the team agreed to post
- Setup steps documented, and existing flows still work

## Sprint 1: 28 December 2026 to 8 January 2027

**Sprint Goal:** The team sees a real Singapore approver's reply in Teams.

**Learned on day 1:** the first end-to-end test showed that the Outlook rule moved requests but not replies. It was fixed the same day.

Results, Sprint Review feedback and the improvement chosen in the Retrospective will be added at the end of the Sprint.
