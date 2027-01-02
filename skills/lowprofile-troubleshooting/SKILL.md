---
name: lowprofile-troubleshooting
description: >-
  Finds out why LowProfile isn't working and tells the user what to change. Use when the user says
  LowProfile is stuck, broken or not doing anything: no replies are found, the inbox check doesn't run or
  fails, nothing is being sent, the app doesn't show, a tool is missing or returns an error, or they press
  "Troubleshoot an issue" in the LowProfile app ("Help me troubleshoot LowProfile."). Also for questions about
  LowProfile billing, refunds or cancelling.
---

# LowProfile troubleshooting

Find the one thing that is wrong, say it in a sentence, and tell the user exactly what to change and
where. For a billing question, go to [Billing](#billing). **Diagnose; don't repair.** Claude never changes Claude's settings, Gmail's settings or the
user's Google account, and never works around a fault by sending mail or calling other tools. The
`lowprofile` skill's safety rules all hold here.

## 1. Look

Call `lowprofile_status`. If the tool isn't there or fails, go to [Connection](#connection). Otherwise
read the result against the table, top to bottom, and stop at the first row that fits what the user
describes. Report every entry of `next` even if they asked about something else.

| What status shows | What is wrong | What the user does |
|---|---|---|
| `next` has `reconnect_mailbox` (`mailbox.status` is `revoked`) | Google's permission to send was revoked, so nothing is sent | Open the link `lowprofile_upgrade` gives and allow sending again. Nothing already sent is lost |
| `next` has `upgrade` (`plan` is `free` or `lapsed`, or `mailbox.status` is `not_authorized`) | LowProfile sends and follows up only on the paid plan, with permission to send from their Gmail | Open the link `lowprofile_upgrade` gives: pay there if a payment is due, then allow sending |
| `step` is `profile` or `activate` | Setup was never finished, so nothing has started | Open LowProfile (`lowprofile_open`), fill in the form and press Handle for me |
| `paused` is true | Sending is paused by their own switch | Open Settings in the app (`lowprofile_open` with `screen: "settings"`) and turn Sending on |
| `next` has `check_inbox` | No inbox check has run lately, so follow-ups and closes are on hold | [The inbox check](#the-inbox-check) |
| `mailbox.matched` is false long after requests went out | Claude's Gmail connector may be reading a different Google account than `address` | Connect Claude's Gmail connector to the account of `address` |
| `next` has `resolve_tasks` | Brokers are waiting on the user, not on LowProfile | Open the app (`lowprofile_open`): the user decides each task there |
| `checkIns.waiting` is above 0 | Nothing is wrong: those brokers confirm a web form by email, so the forms go out a few at a time while Claude is there to read it | Nothing. Check in now, as the `lowprofile` skill says |
| `nextSendAt` is set, counts show `queued` | Nothing is wrong: mail goes out one every 2 minutes, up to 300 a day | Nothing. Say when the next one goes |
| Everything is `awaiting` or `closed`, `next` is empty | Nothing is wrong: brokers take days to weeks to answer | Nothing. Mention that broker mail in spam is never found: they can look there |

If none fits, say what status shows, say that it looks healthy, and ask what they expected to happen.

## The inbox check

The check is a scheduled task in Claude that reads broker replies with the Gmail connector. Work through
these in order; each has one fix.

1. **No task exists.** Offer to create the one in status's `inboxCheckTask` (name, cadence and prompt,
   exactly), and do it once the user says yes. Without scheduled tasks on their plan, they say "check my LowProfile
   inbox" every day or two.
2. **Gmail isn't connected, or its tools are missing** (`search_threads`, `get_thread`). The user
   connects Claude's Gmail connector, with the Google account of `address`.
3. **The task runs but stops to ask for permission.** A scheduled run can't answer a permission prompt.
   In the connector's tool permissions the user sets to *Always allow*: Gmail's `search_threads`,
   `get_thread`, `list_labels`, `create_label` and `label_thread`, and LowProfile's
   `lowprofile_check_in` and `lowprofile_check_inbox`. Gmail's other tools stay on *Always ask*.
4. **The task runs and finds nothing.** Run a check now (lowprofile skill, inbox check). Neither `queries`
   nor `lookups` means nothing is waiting for mail, which is fine. Searches that find no thread mean no broker
   has answered yet, or the Gmail connector reads another account: run the skill's email setup check.
5. **The label is missing.** The `lowprofile` label is a convenience and never stops a check. It needs
   the three label tools on *Always allow*.

## The app doesn't show

`lowprofile_open` returned JSON and no app appeared: this Claude can't display apps here, or failed to.
`appSupported: true` in the result says only that it can, not that the user sees it. Tell the user to open
claude.ai in a browser and ask for LowProfile in a new chat: it is the same account, with nothing to redo.
Answer from the result meanwhile.

## Connection

- No LowProfile tools at all: the connector isn't connected. The user adds or reconnects LowProfile
  under Claude's connectors and signs in with Google.
- Every tool answers `ACCOUNT_NOT_FOUND`: the account was deleted or never finished connecting.
  Reconnecting starts a new one.
- A tool error with a code: the lowprofile skill's errors reference says what each means.
- Anything else: try once more. If it fails again, tell the user what failed, in their words, and stop.

## Billing

Connecting, looking and opting out by hand are free. Having LowProfile send and follow up costs USD 20 a year per profile, paid
through Stripe. Status's `plan` is `free`, `paid` or `lapsed`; `lowprofile_upgrade` gives the link to pay. For a
question about a charge, a refund or cancelling, the user writes to the address on
[lowprofile.io/privacy](https://lowprofile.io/privacy). Deleting the account also ends the subscription.
