# Expressions reference

Enter each one through **fx**. Step names must match exactly, because expressions refer to them (spaces become `_`).

## Both flows

### Approvers

```
createArray('approver1@company.com', 'approver2@company.com', 'your.personal@email.com')
```

The people who can approve. Every address in lowercase.

### Request senders

```
createArray('serviceportal@company.com', 'your.work@company.com')
```

The address that sends approval requests.

## Flow 1: Approver replies

### Is approver reply

```
and(contains(outputs('Approvers'), toLower(triggerOutputs()?['body/from'])), not(or(startsWith(toLower(trim(coalesce(triggerOutputs()?['body/subject'], ''))), 'automatic reply'), startsWith(toLower(trim(coalesce(triggerOutputs()?['body/subject'], ''))), 'fw:'), startsWith(toLower(trim(coalesce(triggerOutputs()?['body/subject'], ''))), 'fwd:'))))
```

True when a listed approver sent the email and it is not an automatic reply or a forward.

### Original requests

```
and(equals(item()?['conversationId'], triggerOutputs()?['body/conversationId']), contains(outputs('Request_senders'), toLower(coalesce(item()?['from'], ''))), less(ticks(item()?['receivedDateTime']), ticks(triggerOutputs()?['body/receivedDateTime'])), contains(toLower(coalesce(item()?['toRecipients'], '')), toLower(triggerOutputs()?['body/from'])))
```

Finds the request in the same conversation that was sent **To** the person who replied. An approver who was only in CC gets no match, so no alert.

### Requests for this offer

```
and(contains(outputs('Request_senders'), toLower(coalesce(item()?['from'], ''))), equals(replace(toLower(trim(coalesce(item()?['subject'], ''))), '[updated] ', ''), replace(toLower(trim(coalesce(first(body('Original_requests'))?['subject'], ''))), '[updated] ', '')), lessOrEquals(ticks(item()?['receivedDateTime']), ticks(first(body('Original_requests'))?['receivedDateTime'])))
```

Every request with the same subject, up to the one that was answered. `[UPDATED]` is ignored when comparing.

### Approval level

```
length(union(body('Level_recipients'), body('Level_recipients')))
```

`Level recipients` lists who each request went to. A `union` of a list with itself removes duplicates, so sending the same request again does not add a level.

### Reply text

```
toLower(first(split(coalesce(triggerOutputs()?['body/bodyPreview'], ''), 'From:')))
```

The start of the email, without the quoted original.

### Decision

```
if(and(or(contains(outputs('Reply_text'), 'approve'), contains(outputs('Reply_text'), 'go ahead'), contains(outputs('Reply_text'), 'proceed')), not(or(contains(outputs('Reply_text'), 'not'), contains(outputs('Reply_text'), 'n''t'), contains(outputs('Reply_text'), 'n’t'), contains(outputs('Reply_text'), 'disapprove'), contains(outputs('Reply_text'), 'reject'), contains(outputs('Reply_text'), 'declin'), contains(outputs('Reply_text'), 'hold'), contains(outputs('Reply_text'), 'before'), contains(outputs('Reply_text'), 'once'), contains(outputs('Reply_text'), 'if '), contains(outputs('Reply_text'), '?')))), 'Looks approved', 'Needs review')
```

Shows **Looks approved** only for a clear approval. Negatives, conditions and questions show **Needs review**, because a wrong "approved" costs more than opening an email.

## Flow 2: Approval reminder

### Approvers asked

```
contains(toLower(coalesce(triggerOutputs()?['body/toRecipients'], '')), item())
```

The listed approvers who are on the To line of this request.

### Is new request

```
and(contains(outputs('Request_senders'), toLower(triggerOutputs()?['body/from'])), not(startsWith(toLower(trim(coalesce(triggerOutputs()?['body/subject'], ''))), 're:')), greater(length(body('Approvers_asked')), 0))
```

True for a new request sent to at least one listed approver.

### Approver replies

```
and(equals(item()?['conversationId'], triggerOutputs()?['body/conversationId']), greater(ticks(item()?['receivedDateTime']), ticks(triggerOutputs()?['body/receivedDateTime'])), contains(body('Approvers_asked'), toLower(coalesce(item()?['from'], ''))), not(or(startsWith(toLower(trim(coalesce(item()?['subject'], ''))), 'automatic reply'), startsWith(toLower(trim(coalesce(item()?['subject'], ''))), 'fw:'), startsWith(toLower(trim(coalesce(item()?['subject'], ''))), 'fwd:'))))
```

Replies in the same conversation from someone who was asked. If there are none, the reminder posts.

## Time zone

`addHours(..., 8, ...)` converts UTC to UTC+8, which has no daylight saving.
