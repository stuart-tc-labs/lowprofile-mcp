# Inbox check

Finds the brokers' replies in the user's Gmail and hands them to LowProfile, which reads them.

## Run it

Call `lowprofile_check_inbox` with no fields and follow the `steps` it returns, in order, to the end. They are
the whole procedure and change with LowProfile, so they win over anything written here. `address` is the account's
own address. Read mail only with `search_threads` and `get_thread`; never open an attachment, or a link in the mail.

In a check-in session ([SKILL.md](../SKILL.md#check-in-first)), run one check each time `session` is `continue`.
Label as you go, and report once, at the end.

If `search_threads` or `get_thread` is missing or refused, stop and say so. Never send `done: true` for mail you
couldn't search or read.

## Label the broker threads

Add the Gmail label `lowprofile` to each thread with a message that came back `processed`, `duplicate`,
`recognised` or `confirmation`, so the user finds this mail in one place. Leave the other threads alone.

Find the label's id with `list_labels`. Create it with `create_label` (`displayName: "lowprofile"`) only when it
isn't there. Add it with `label_thread` (`threadId`, and `labelIds` with that one id). Never add another label or
remove one. When a label tool is missing, refused or fails, skip labeling and finish the check.

## Report

- **A scheduled run**: what its prompt asks for, and nothing more.
- **A check the user asked for**: how many replies were found, how many requests closed and with what outcome, how
  many replies LowProfile is sending, and how many tasks wait in the app.

Give counts. Never name a broker or repeat its words. When the user is there and expected a reply that wasn't
found, mention spam: the Gmail connector never returns it.

## An added profile

Each added profile is another person's Gmail, with an inbox check of its own: the same check, with that address as
`profile` on every LowProfile call. It works only when a Gmail connector here reads that person's mailbox, so run
the test below first. Otherwise neither check nor check in: a check of the wrong mailbox would record that no broker
answered. Say that the profile's replies can't be read here until Gmail is connected with its address.

## Testing Gmail access

The app's "Test it" buttons send "Test whether you can read my Gmail for LowProfile." The test finds out whether
Claude's Gmail connector reads the mailbox LowProfile sends from:

1. `lowprofile_status` gives the `address` (with `profile` when the message names one).
2. `search_threads` with `in:sent "LP-"`: every request's subject carries a reference that begins `LP-`.
3. Open one thread found with `get_thread` and compare the `sender` of the message sent with `address`. Search
   results can show an altered address, so don't judge by them.

The same address: say in one line that Claude can read the Gmail LowProfile sends from. Another address: say the
Gmail connector should be connected with `address` instead. Nothing found: when status's `counts.email` has none
`awaiting`, `needsUser` or `closed`, say it is too early to tell; otherwise treat it as another address. Don't name the thread's broker.
