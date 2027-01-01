# Status

"How's it going?" is answered by the app: `lowprofile_open` ([below](#the-app)). `lowprofile_status` is
for when something isn't working. LowProfile runs on its own:
report what `next` names, and ask the user for nothing else. Report every entry of `next` first, in its
order. In a scheduled run, say it in one line and don't call `lowprofile_upgrade`: its link works once and for 15
minutes, so the user asks for it when they are there.

| `next` | Tell the user | Then |
|---|---|---|
| `reconnect_mailbox` | Google's permission to send from their Gmail was revoked, so sending stopped | Call `lowprofile_upgrade` and give them its link: they allow sending again there. Inbox checks still work |
| `upgrade` | They are on the free plan (`plan` is `free`), their plan lapsed (`lapsed`), or LowProfile was never allowed to send from their Gmail: it sends and follows up only on the paid plan | Call `lowprofile_upgrade` and give them its link as it is: they pay there if a payment is due (USD 20 a year per profile), then allow sending |
| `set_profile`, `activate` | Setup isn't finished | `lowprofile_open` ([onboarding](onboarding.md)) |
| `check_inbox` | An inbox check is due: a form's confirmation email is waiting to be read, or there was no recent check and follow-ups and closes are on hold | Run the [inbox check](inbox-check.md); if no daily task is set up, the user can ask for one ([scheduling](scheduling.md)) |
| `resolve_tasks` | `openTasks` things are waiting on them: a decision, or a detail a broker needs | Offer once to open the app, where they decide or add it ([tasks](tasks.md)); they can wait |

Then the summary:

- `paused`: sending is paused by the user's choice.
- `counts.email` (requests sent by email) and `counts.form` (web forms LowProfile submits itself):
  `queued`, `awaiting` (waiting for the broker), `needsUser` (has a task, or waits for a detail the user hasn't given), `closed`, and the closed ones
  by `outcomes`.
- `nextSendAt` and `inboxCheckedThrough` (the last inbox check), in the user's `timezone`.
- `mailbox.matched: false`: no inbox check has yet found a reply in one of LowProfile's own threads.
  That is normal until the first broker answers. If it stays false long after requests went out, Claude's
  Gmail connector may be signed in to another Google account than `address`: ask the user to check.

Status names no broker. When the user asks about brokers by name, open the app on `requests`: it lists
every opt-out by stage, and a broker's name opens its request. Before activation, `setup` holds what the
profile still lacks and the preview's `counts`.

Outcomes that need explaining (`undeliverable`: the mail bounced; LowProfile tries again once it knows another address):

- `no_response`: no answer to the request or its follow-ups, so LowProfile stopped.
- `no_further_reply`: the broker acknowledged the request and wrote nothing more by its deadline, so LowProfile
  counts it as done. Never say "removed": the broker didn't say so.
- `submitted`: LowProfile submitted the web form. Never say "removed": a form doesn't prove deletion.
- `likely_complete`, `not_confirmed`: the user reads the replies themself (`inboxChecks: false`), so LowProfile
  can't tell. The first is a broker known to finish from one request; the second is one whose time to answer has
  passed. Never call either one done: the broker's reply, if any, is in the user's Gmail. Once they have read it,
  they say in the app what it was (Opt outs, for one broker or several at once).
- `failed`: LowProfile couldn't submit the web form. It tries again by itself once the form is fixed.
- `skipped`: not sent, because the user once skipped it, or it lists work addresses only.
- `cancelled`: not sent, because the broker left LowProfile's list first.

## The app

`lowprofile_open` opens the LowProfile app: Get started until the account is active, and after that five
tabs. `screen` picks the one to open:

| The user wants | `screen` |
|---|---|
| To open LowProfile, or how it is going | leave it out (`overview`) |
| To see their opt-outs | `requests`: the opt-outs grouped by stage |
| To see one broker's request | `request`, with `broker` (its slug): the timeline of that request |
| To change their details | `profile`: a form they edit and save themselves |
| To pause or resume sending | `settings` |
| To know what to ask | `help` |

Where the app is displayed, add one line at most: the app is the answer. Where it isn't, relay the
result's `summary`. `stages` counts the opt-outs that are `queued` (waiting for a send slot), `sent` (no
answer yet), `in_progress` (the broker has answered and the request is still open), `needs_you` (a detail to add, or an open
task), `done`, `likely_complete` and `not_confirmed` (above), and `failed` (closed without reaching the broker). Count only `done` as done.
`needsYou` is how many things wait on the user. The result names no broker.

The user changes the profile and settings and decides tasks in the app; Claude never does it for them. A button there
can also send the user's request to this conversation ("Help me troubleshoot LowProfile."): treat it as typed, with the same
confirmations as ever. No button sends a broker's name.

## One broker

`lowprofile_open` with `screen: "request"` and the broker's slug opens that broker's request in the app:
its timeline, what the broker wrote, what happens next and, if it waits on the user, the options. The
result gives Claude only the counts. A slug Claude guessed wrong is `UNKNOWN_BROKER`: open `requests`
instead, where the user picks the broker.
