# Build guide

Step-by-step instructions for both flows in Power Automate's **new designer**. Names, addresses and the email subject are placeholders.

## Before you start

You need Power Automate, Outlook and Teams on your work account, plus a personal email address for testing.

**Outlook folder and rule**

1. Create a folder named **Business Offer Approvals**.
2. Create a rule: subject includes `[Offer Approval]`, move to **Business Offer Approvals**, stop processing more rules.
3. Place it above any other rule that could move the same emails.

Use the subject as the **only** condition. A From condition would move the requests but not the approvers' replies, so reply alerts would never post.

**Two address lists**

Each flow starts with two lists, so addresses are changed in one place per flow. Write every address in lowercase.

| List | Who is on it | For testing only |
|---|---|---|
| Approvers | Everyone who can approve an offer | Your personal email |
| Request senders | The Service Portal sender address | Your work email |

The list covers the Singapore and Malaysia approvers. Another country starts getting alerts once its approvers are added to both flows.

**How to enter an expression**

Click the field, select **fx**, paste the expression, then select **Add**. Do not type an `@` in front of it. Rename each step exactly as shown, because later expressions refer to those names.

## Flow 1: Approver replies

This flow alerts the team when an approver on the To line replies. The finished flow looks like this:

```
When a new email arrives (V3)
Approvers
Request senders
Is approver reply
  True:
    Get approval emails
    Original requests
    Was asked to approve
      True:
        Requests for this offer
        Level recipients
        Reply text
        Decision
        Post approver reply
        Post reminders stopped
      False: empty
  False: empty
```

### Step 1.1 Create the flow

1. Go to make.powerautomate.com and sign in with your work account.
2. Select **+ Create**, then **Automated cloud flow**.
3. Name it `Greenlight – Approver replies`.
4. Choose **When a new email arrives (V3)** (Office 365 Outlook), then **Create**.

### Step 1.2 Set up the trigger

Click the trigger, then **Advanced parameters**, **Show all**.

| Field | Value |
|---|---|
| Folder | Business Offer Approvals |
| Subject Filter | `Offer Approval` (no brackets) |
| Importance | Any |
| Only with Attachments | No |
| Include Attachments | No |
| To, CC, To or CC, From | Leave blank |

### Step 1.3 Add the approver list

Select **⊕**, **Add an action**, **Compose** (Data Operation). Rename it `Approvers`. In **Inputs**, enter through fx:

```
createArray('approver1@company.com', 'approver2@company.com', 'your.personal@email.com')
```

### Step 1.4 Add the request sender list

Add another **Compose** below it. Rename it `Request senders`. In **Inputs**, enter through fx:

```
createArray('serviceportal@company.com', 'your.work@company.com')
```

### Step 1.5 Check that an approver sent it

Add a **Condition** (Control). Rename it `Is approver reply`. Left box, through fx:

```
and(contains(outputs('Approvers'), toLower(triggerOutputs()?['body/from'])), not(or(startsWith(toLower(trim(coalesce(triggerOutputs()?['body/subject'], ''))), 'automatic reply'), startsWith(toLower(trim(coalesce(triggerOutputs()?['body/subject'], ''))), 'fw:'), startsWith(toLower(trim(coalesce(triggerOutputs()?['body/subject'], ''))), 'fwd:'))))
```

Middle box: **is equal to**. Right box, through fx: `true`.

This skips everyone who is not on the list, automatic replies and forwards. Leave **False** empty. The next steps go inside **True**.

### Step 1.6 Get the emails in the folder

Inside **True**, add **Get emails (V3)** (Office 365 Outlook). Rename it `Get approval emails`.

| Field | Value |
|---|---|
| Folder | Business Offer Approvals |
| Subject Filter | `Offer Approval` |
| Fetch Only Unread Messages | No |
| Include Attachments | No |
| Top | `100` |

### Step 1.7 Find the original request

Add **Filter array** (Data Operation). Rename it `Original requests`. In **From**, through fx:

```
body('Get_approval_emails')?['value']
```

Select **Edit in advanced mode**, then enter through fx:

```
and(equals(item()?['conversationId'], triggerOutputs()?['body/conversationId']), contains(outputs('Request_senders'), toLower(coalesce(item()?['from'], ''))), less(ticks(item()?['receivedDateTime']), ticks(triggerOutputs()?['body/receivedDateTime'])), contains(toLower(coalesce(item()?['toRecipients'], '')), toLower(triggerOutputs()?['body/from'])))
```

This finds the request in the same conversation that was sent **To** the person who replied.

### Step 1.8 Check that they were asked to approve

Add a **Condition**. Rename it `Was asked to approve`.

- Left, through fx: `length(body('Original_requests'))`
- Middle: **is greater than**
- Right: `0`

This is the step that ignores approvers who are only in CC. The remaining steps go inside its **True** branch.

### Step 1.9 Find all requests for this offer

Add **Filter array**. Rename it `Requests for this offer`. In **From**, through fx:

```
body('Get_approval_emails')?['value']
```

Select **Edit in advanced mode**, then enter through fx:

```
and(contains(outputs('Request_senders'), toLower(coalesce(item()?['from'], ''))), equals(replace(toLower(trim(coalesce(item()?['subject'], ''))), '[updated] ', ''), replace(toLower(trim(coalesce(first(body('Original_requests'))?['subject'], ''))), '[updated] ', '')), lessOrEquals(ticks(item()?['receivedDateTime']), ticks(first(body('Original_requests'))?['receivedDateTime'])))
```

This finds every request for the same offer, up to the one that was answered.

### Step 1.10 List who each request went to

Add **Select** (Data Operation). Rename it `Level recipients`.

1. In **From**, through fx: `body('Requests_for_this_offer')`
2. Next to **Map**, select the icon that switches to text mode, so that one box replaces the two columns.
3. In **Map**, through fx: `toLower(coalesce(item()?['toRecipients'], ''))`

Step 1.13 counts the different recipients in this list. That count is the approval level in the alert.

### Step 1.11 Read the reply

Add **Compose**. Rename it `Reply text`. In **Inputs**, through fx:

```
toLower(first(split(coalesce(triggerOutputs()?['body/bodyPreview'], ''), 'From:')))
```

### Step 1.12 Label the reply

Add **Compose**. Rename it `Decision`. In **Inputs**, through fx:

```
if(and(or(contains(outputs('Reply_text'), 'approve'), contains(outputs('Reply_text'), 'go ahead'), contains(outputs('Reply_text'), 'proceed')), not(or(contains(outputs('Reply_text'), 'not'), contains(outputs('Reply_text'), 'n''t'), contains(outputs('Reply_text'), 'n’t'), contains(outputs('Reply_text'), 'disapprove'), contains(outputs('Reply_text'), 'reject'), contains(outputs('Reply_text'), 'declin'), contains(outputs('Reply_text'), 'hold'), contains(outputs('Reply_text'), 'before'), contains(outputs('Reply_text'), 'once'), contains(outputs('Reply_text'), 'if '), contains(outputs('Reply_text'), '?')))), 'Looks approved', 'Needs review')
```

Clear approvals show **Looks approved**. Everything else shows **Needs review**.

### Step 1.13 Post the alert

Add **Post message in a chat or channel** (Microsoft Teams). Rename it `Post approver reply`. Choose Post as **Flow bot**, Post in **Chat with Flow bot**, and yourself as **Recipient**.

During testing, messages go only to you. They switch to the **Offer Approvals** group chat at go-live: Post in **Group chat**, then select that chat.

Build the message line by line:

| Line | Type | Then insert |
|---|---|---|
| 1 | `Business offer reply:` | ⚡ **Outputs** of Decision |
| 2 | `Approval level:` | fx `length(union(body('Level_recipients'), body('Level_recipients')))` |
| 3 | `Approver:` | fx `triggerOutputs()?['body/from']` |
| 4 | `Offer:` | fx `triggerOutputs()?['body/subject']` |
| 5 | `Received:` | fx `addHours(triggerOutputs()?['body/receivedDateTime'], 8, 'ddd d MMM yyyy, h:mm tt')` |

Select **Save**. If a **For each** box appears around the step, undo the last value and insert it again through fx.

### Step 1.14 Post that reminders have stopped

Below `Post approver reply`, add another **Post message in a chat or channel**. Rename it `Post reminders stopped`. Use the same Teams settings as Step 1.13.

| Line | Type | Then insert |
|---|---|---|
| 1 | `Reminders stopped for this request` | Nothing |
| 2 | `Offer:` | fx `triggerOutputs()?['body/subject']` |
| 3 | `Replied by:` | fx `triggerOutputs()?['body/from']` |
| 4 | `An approver has replied, so no more reminders will be sent. Other approval levels keep their own reminders.` | Nothing |

Select **Save**.

## Test Flow 1

Send each request from your **work** email, then use **Reply all** from your **personal** email. Use made-up details only.

Start every subject with `[Offer Approval]` and give each test its own ending, such as `Test 1`. For the first test, select **Test**, **Manually**, **Test** in the flow.

In the body of every request, write only `Test request`. Personal email apps often quote the original message under the reply, so extra words there could change the label.

| Test | Request from work email | Reply all from personal email | Expected |
|---|---|---|---|
| 1 | To: personal. CC: work | Pls go ahead | Looks approved, approval level 1 |
| 2 | To: personal. CC: work | Not approved | Needs review |
| 3 | To: personal. CC: work | Can this be approved today? | Needs review |
| 4 | To: work. CC: personal | Pls go ahead | No message |
| 5 | To: personal. CC: work | Change the subject to start with `Automatic reply:` | No message |
| 6 | Same subject as Test 1, sent as a new email. To: personal and work | Approved | Looks approved, approval level 2 |

In tests 1, 2, 3 and 6, a Reminders stopped message should follow the alert.

If you test by replying to a request that was sent to you, add yourself to CC. Outlook leaves the sender out of Reply all, so the reply would not reach the folder.

Test 4 proves the CC rule. Pass all six before starting Flow 2.

## Flow 2: Approval reminder

This flow posts when a request is sent, waits 24 hours, then posts one reminder if nobody on the To line has replied. The finished flow looks like this:

```
When a new email arrives (V3)
Approvers
Request senders
Approvers asked
Is new request
  True:
    Post sent for approval
    Delay
    Get approval emails
    Approver replies
    No reply yet
      True:
        Post reminder
      False: empty
  False: empty
```

### Step 2.1 Create the flow and trigger

Create another **Automated cloud flow** named `Greenlight – Approval reminder`. Use the same trigger and settings as Step 1.2.

### Step 2.2 Add the two lists

Add the `Approvers` and `Request senders` Compose steps again, exactly as in Steps 1.3 and 1.4.

### Step 2.3 Find which approvers were asked

Add **Filter array**. Rename it `Approvers asked`. In **From**, through fx:

```
outputs('Approvers')
```

Select **Edit in advanced mode**, then enter through fx:

```
contains(toLower(coalesce(triggerOutputs()?['body/toRecipients'], '')), item())
```

This keeps only the listed approvers who are on the To line.

### Step 2.4 Check that it is a new request

Add a **Condition**. Rename it `Is new request`. Left box, through fx:

```
and(contains(outputs('Request_senders'), toLower(triggerOutputs()?['body/from'])), not(startsWith(toLower(trim(coalesce(triggerOutputs()?['body/subject'], ''))), 're:')), greater(length(body('Approvers_asked')), 0))
```

Middle box: **is equal to**. Right box, through fx: `true`. The next steps go inside **True**.

### Step 2.5 Post that the offer was sent

Add **Post message in a chat or channel**. Rename it `Post sent for approval`. Use the same Teams settings as Step 1.13.

| Line | Type | Then insert |
|---|---|---|
| 1 | `Offer sent for business approval` | Nothing |
| 2 | `Offer:` | fx `triggerOutputs()?['body/subject']` |
| 3 | `Approver:` | fx `triggerOutputs()?['body/toRecipients']` |
| 4 | `Sent:` | fx `addHours(triggerOutputs()?['body/receivedDateTime'], 8, 'ddd d MMM yyyy, h:mm tt')` |
| 5 | `One reminder will post after 24 hours if no approver has replied.` | Nothing |

### Step 2.6 Wait

Add **Delay** (Schedule) below the message. For testing, set Count `3` and Unit **Minute**. It changes to 24 hours at go-live.

### Step 2.7 Get the emails in the folder

Add **Get emails (V3)**. Rename it `Get approval emails`. Use the same settings as Step 1.6.

### Step 2.8 Look for a reply

Add **Filter array**. Rename it `Approver replies`. In **From**, through fx:

```
body('Get_approval_emails')?['value']
```

Select **Edit in advanced mode**, then enter through fx:

```
and(equals(item()?['conversationId'], triggerOutputs()?['body/conversationId']), greater(ticks(item()?['receivedDateTime']), ticks(triggerOutputs()?['body/receivedDateTime'])), contains(body('Approvers_asked'), toLower(coalesce(item()?['from'], ''))), not(or(startsWith(toLower(trim(coalesce(item()?['subject'], ''))), 'automatic reply'), startsWith(toLower(trim(coalesce(item()?['subject'], ''))), 'fw:'), startsWith(toLower(trim(coalesce(item()?['subject'], ''))), 'fwd:'))))
```

Only a reply from someone on the To line counts.

### Step 2.9 Check whether anyone replied

Add a **Condition**. Rename it `No reply yet`.

- Left, through fx: `length(body('Approver_replies'))`
- Middle: **is equal to**
- Right: `0`

### Step 2.10 Post the reminder

Inside **True**, add **Post message in a chat or channel**. Rename it `Post reminder`. Use the same Teams settings.

| Line | Type | Then insert |
|---|---|---|
| 1 | `Reminder: no approver reply after 24 hours`. Please follow up accordingly. | Nothing |
| 2 | `Offer:` | fx `triggerOutputs()?['body/subject']` |
| 3 | `Sent to:` | fx `triggerOutputs()?['body/toRecipients']` |
| 4 | `Sent:` | fx `addHours(triggerOutputs()?['body/receivedDateTime'], 8, 'ddd d MMM yyyy, h:mm tt')` |

Select **Save**.

## Test Flow 2

Keep the Delay at 3 minutes and use a new subject ending for each test. Flow 1 also reacts to the replies, which is expected.

| Test | Request from work email | Then | Expected |
|---|---|---|---|
| 1 | To: personal. CC: work | Do not reply | Sent message, then one reminder after about 3 minutes |
| 2 | To: personal. CC: work | Reply all from personal within 3 minutes | Sent message, no reminder |
| 3 | To: work. CC: personal | Do not reply | No message, because no approver is on To |

## Go live

- [ ] Confirm that company policy allows these alerts, and whether they may show candidate names
- [ ] Remove your personal email from `Approvers` in both flows
- [ ] Remove your work email from `Request senders` in both flows
- [ ] Set the Delay in Flow 2 to 24 hours
- [ ] Create the group chat **Offer Approvals**, add the icon and send one message
- [ ] Change **Post in** to that group chat in all four Teams steps
- [ ] Save both flows, check that they are on, and cancel any test runs still waiting
- [ ] Ask the team to CC the flow owner by name on every business offer approval
- [ ] Add a co-owner to both flows
- [ ] Compare the first real alert with the reply in Service Portal
