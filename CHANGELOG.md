# Changelog

## v1.1 – 28 Dec 2026 · Live

- **Fixed:** the Outlook rule had a From condition, so approvers' replies never reached the watched folder and no reply alert posted. The subject is now the only condition.
- **Added:** Malaysia approvers, in both flows.
- **Changed:** the sent message and the reply alert now say `Approver:` instead of `Sent to:` and `From:`.
- **Tested:** request, reply alert and "reminders stopped" message, end to end from the real portal.

## v1.0 – 28 Dec 2026

First version, switched on for Singapore approvals.

- **Flow 1, Approver replies:** posts each reply from an approver on the To line, labels it, shows the approval level, and confirms that reminders have stopped.
- **Flow 2, Approval reminder:** posts when a request is sent, then once after 24 hours if nobody who was asked has replied.
