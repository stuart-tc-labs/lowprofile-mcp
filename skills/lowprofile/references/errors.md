# Tool errors

A LowProfile tool error is JSON: `{"error": <code>, "message": <what was wrong>}`; `UPGRADE_REQUIRED`
adds `upgrade`, a one-time link.

| Code | Means | Do |
|---|---|---|
| `ACCOUNT_NOT_FOUND` | No account: deleted, or never finished connecting | Tell the user. To start again they reconnect LowProfile |
| `UPGRADE_REQUIRED` | The call needs the paid plan, or LowProfile was never allowed to send from the user's Gmail | Give the user `upgrade.url` as it is, in one line, and say what it is for: paying if a payment is due, then allowing sending. Don't retry until they have |
| `UPGRADE_NOT_DUE` | `lowprofile_upgrade` was called for a profile that already has the paid plan and may send | Nothing to do; carry on |
| `INBOX_CHECK_OFF` | The user turned inbox checks off in the app's Settings | Stop the check; nothing was read or recorded. A scheduled run reports it in its one line. Tell the user they can turn checks back on in Settings (`lowprofile_open` with `screen: "settings"`), and don't retry until they have |
| `INVALID_MESSAGE` | A submitted message was copied wrongly; the message says which and names the field | Nothing was submitted. Copy that field again from the Gmail message and send the same call |
| `PROFILE_NOT_FOUND` | No added profile has the address in `profile` | Use an address from status's `profiles`, exactly; leave `profile` out for the user's own account |
| `PROFILE_LIMIT` | The account holds as many added profiles as it can | Tell the user. Room is made only by removing one: `lowprofile_delete_account` with its address as `profile` |
| `UNKNOWN_BROKER` | No broker, or no request, has that slug | The user picks brokers in the app: `lowprofile_open` on the screen that fits |

**In a scheduled run**, never call `lowprofile_upgrade` or give a link, which works for 15 minutes only: say in the
report what the user has to do, and that they can ask for the link.

**Invalid input** (the tool rejects its arguments and names a field): fix only that field and send the
same call again.

Anything else, or a Gmail connector failure: retry once. If it fails again, stop and tell the user what
failed (a scheduled run, in its report). Never work around an error with other tools or by sending mail.
