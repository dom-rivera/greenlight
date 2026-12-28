# Notification scenarios

When Greenlight posts to the Teams group chat, when it stays quiet, and why.

## When you get a notification

Only the approvers on the **To** line of a request count as its approvers. Greenlight sees a request only if the flow owner is in CC by name.

In these examples, a request goes **To** Approver A and Approver B, with Approver C in **CC**. All three are on the approver list.

| What happens | Notification | Why |
|---|---|---|
| Service Portal sends the request | Yes: Offer sent for business approval | At least one listed approver is on To |
| Approver A or B replies "Approved" or "Pls go ahead" | Yes: Business offer reply, Looks approved | They were asked to approve |
| Approver A or B asks a question, declines or is unclear | Yes: Business offer reply, Needs review | Someone should read the email |
| Approver A and B both reply | Yes: two alerts | One alert for each reply |
| Approver C replies | No | In CC only |
| Anyone else replies, including our team | No | Not on the approver list |
| An approver's automatic (out-of-office) reply arrives | No | Not a decision |
| An approver forwards the email | No | Not a decision |
| 24 hours pass and neither A nor B has replied | Yes: one reminder | Nobody who was asked has answered |
| Approver A or B replies within 24 hours, even with a question | No reminder | One reply is enough to stop it |
| Only Approver C replies within 24 hours | Yes: one reminder | A and B still have not answered |
| An approver replies after the reminder | Yes: Business offer reply | Reply alerts never stop |
| An approver uses Reply instead of Reply all | No reply alert, and the reminder still posts | The reply never reaches the flow owner |
| The flow owner is not in CC by name | Not reliable | The distro delivers only some emails |
| No listed approver is on To | No | Greenlight does not track the request |

Every Business offer reply alert is followed straight away by a **Reminders stopped** message for that request.

Attachments make no difference. Alerts post with or without them, and Greenlight never opens or shares the files.

### Several levels of approval

Each level is a separate Service Portal request, so each one gets its own sent message, reply alerts and 24-hour reminder. A reply at one level does not stop the reminder for another.

The reply alert shows the approval level. Greenlight counts it from the order in which requests for the same offer went to different approvers: the first is level 1, the next is level 2, and so on.

"Looks approved" covers **one level only**. Greenlight does not know how many levels an offer needs, so check that all of them are approved before proceeding.

### What the messages look like

When the request is sent (Flow 2):

```
Offer sent for business approval
Offer: [Offer Approval] Candidate - Job title
Approver: approver.a@company.com; approver.b@company.com
Sent: Wed 23 Dec 2026, 6:15 PM
One reminder will post after 24 hours if no approver has replied.
```

When an approver replies (Flow 1):

```
Business offer reply: Looks approved
Approval level: 1
Approver: approver.a@company.com
Offer: Re: [Offer Approval] Candidate - Job title
Received: Thu 24 Dec 2026, 1:24 PM
```

Straight after the reply alert (Flow 1):

```
Reminders stopped for this request
Offer: Re: [Offer Approval] Candidate - Job title
Replied by: approver.a@company.com
An approver has replied, so no more reminders will be sent. Other approval levels keep their own reminders.
```

After 24 hours with no reply (Flow 2):

```
Reminder: no approver reply after 24 hours. Please follow up accordingly.
Offer: [Offer Approval] Candidate - Job title
Sent to: approver.a@company.com; approver.b@company.com
Sent: Wed 23 Dec 2026, 6:15 PM
```
