# Maintenance guide

## Common changes

### Add or remove an approver
Edit the `Approvers` step in **both** flows. Keep every address in lowercase, then save. In-progress runs of Flow 2 keep the list they started with, and each run waits its full 24 hours even after a reply.

### Add another country
Add its approvers to `Approvers` in both flows. The messages name no country, so nothing else changes. First check that the country's requests use the same subject wording and that the flow owner is in CC.

### Change the reminder time
Edit `Delay` in Flow 2, and update "24 hours" in both Flow 2 messages.

### Recognise another approval phrase
Add another `contains(outputs('Reply_text'), 'phrase')` to the first `or(...)` in `Decision`. Leave anything ambiguous out, so that it shows **Needs review**.

### Post to a different chat
Change **Group chat** in all four Teams steps: two in each flow.

### Re-run an email after a fix
In the flow, choose **Test**, **Automatically**, **With a recently used trigger**, and pick the run.

## Troubleshooting

| Problem | What to check |
|---|---|
| The flow does not run | Did the email land in Business Offer Approvals? Check Junk too |
| The sent message posts, but reply alerts never do | Does the Outlook rule have a From condition? Remove it, so that replies are moved too |
| `Is approver reply` goes to False | Is the address in `Approvers`, spelled correctly and in lowercase? |
| `Was asked to approve` goes to False | Was the approver on To? Is the original request still in the folder? Is its sender in `Request senders`? |
| "Pls go ahead" shows Needs review | Look at the output of `Reply text`. An external email warning may contain the word "not" |
| A reminder posts despite a reply | Did they use Reply all? Is the reply still in the folder? Is Fetch Only Unread Messages set to No? |
| An expression is refused | Paste it through fx, and check that the step names match exactly |
| The same alert posts twice | Compare the two runs. Emails with attachments can start a flow twice under some security settings |

## Known limits

- **Flow owner's mailbox:** if the owner is not in CC, nothing posts and no error shows.
- **Approver list:** a new approver gets no alerts until added to both flows.
- **Updated requests:** an `[UPDATED]` request starts its own timer. The earlier one can still trigger a reminder.
- **Follow-ups from Service Portal:** one sent to an approver without `RE:` in the subject counts as a new request.
- **24 hours includes weekends:** a Friday request can trigger a reminder on Saturday.
- **Folder:** keep requests and replies there, or Greenlight cannot match them.
- **Approval level:** it follows the order requests were sent. If an earlier level is sent again after a later one, its reply shows the later level's number. The total number of levels is not known.
