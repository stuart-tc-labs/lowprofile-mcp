# Inbox check

Finds the brokers' replies in the user's Gmail and hands them to LowProfile, which reads them.

## Run it

Call `lowprofile_check_inbox` with no fields and follow the `steps` it returns, in order, to the end. They are
the whole procedure and change with LowProfile, so they win over anything written here. `address` is the account's
own address. Read mail only with `search_threads` and `get_thread`; never open an attachment, or a link in the mail.

In a check-in session ([SKILL.md](../SKILL.md#check-in-first)), run one check each time `session` is `continue`.
Label as you go, and report once, at the end.

If `search_threads` or `get_thread` is missing or refused, stop and say so. Never send `done: true` for mail you
couldn't search or read. When the user is there, also report it: `lowprofile_report_email_setup` with `access`
`"no"`, and the `profile` being checked. LowProfile then holds the forms whose confirmation emails nobody could read.

## Label the broker threads

Add the Gmail label `lowprofile` to each thread with a message that came back `processed`, `duplicate`,
`recognised` or `confirmation`, so the user finds this mail in one place. Leave the other threads alone.

Find the label's id with `list_labels`. Create it with `create_label` (`displayName: "lowprofile"`) only when it
isn't there. Add it with `label_thread` (`threadId`, and `labelIds` with that one id). Never add another label or
remove one. When a label tool is missing, refused or fails, skip labeling and finish the check.

## Report

- **A scheduled run**: what its prompt asks for, and nothing more.
- **A check the user asked for**: how many replies were found, how many requests closed and with what outcome, how
  many replies LowProfile is sending, and how many tasks wait in the app. On the free version (status's `byHand`
  has counts): how many replies were found, and how many opt-outs are done or need attention.

Give counts. Never name a broker or repeat its words. When the user is there and expected a reply that wasn't
found, mention spam: the check leaves it out. Mail in Trash is searched, so a deleted reply still counts.

## An added profile

Each added profile is another person's Gmail, with an inbox check of its own: the same check, with that address as
`profile` on every LowProfile call. It works only when a Gmail connector here reads that person's mailbox, so run
the check below first. Otherwise neither check nor check in: a check of the wrong mailbox would record that no broker
answered. Say that the profile's replies can't be read here until Gmail is connected with its address.

## Checking the email setup

The app's "Check setup" button asks for this, in setup and in Settings, and so does the Fix button on Overview. Call `lowprofile_status` (with
`profile` when the message names one) and follow its `emailSetupSteps`. They find out three things: whether Claude's Gmail
connector reads the mailbox LowProfile sends from, whether Claude can create scheduled tasks, and whether the
[daily check](scheduling.md) is one of them. `lowprofile_report_email_setup` records the result; the app shows it.
Read no subject or text for it. It is no check-in and sends nothing.

`emailAccess.status` is about Gmail: `works`; `not_connected` (Claude has no Gmail connector, or it fails);
`other_account` (it reads another Gmail, and should be connected with `address` instead); or `unknown` (not
checked, or nothing shows whose Gmail it is). `emailSetup.dailyCheck` is about the schedule: `running` (a scheduled check
arrived), `set_up`, `not_set_up`, `unavailable` (no scheduled tasks here) or `unknown`. `emailSetupSteps` is null when the
user reads the replies themself: there is nothing to check.
