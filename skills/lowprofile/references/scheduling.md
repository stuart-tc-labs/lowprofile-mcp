# Scheduling the inbox check

LowProfile follows up, and closes silent requests, only after a recent inbox check. A daily task lets the
user set LowProfile up once and leave it, but it is the user's choice: set it up only when the user asks
for it, in words or with the app's "Check setup" button (in setup and in Settings; Fix on Overview), which sends
"Check my LowProfile email setup, and set up the daily inbox check if it isn't there." Never create it unprompted. If the user
reads the replies themself (`inboxChecks: false`), don't offer it: they let Claude read them first, in the
app's Settings.

Status's `inboxCheckTask` holds the same name, cadence and prompt in every `lowprofile_open` and `lowprofile_status` result.

Before creating it, look at the user's scheduled tasks if Claude can list them, and don't make a second one.

- **Name**: `LowProfile inbox check`
- **Cadence**: once a day, every day, at `inboxCheckTask.time` in `inboxCheckTask.timezone` (3:00 a.m.
  in the account's time zone), an hour the user is unlikely to be at their computer. If Claude can't set
  a time, any time of day works.
- **Prompt**: `inboxCheckTask.prompt`, copied exactly.

The check-in with `trigger: "scheduled"` is how the app shows that the daily check runs. It also lets out the
forms that need a confirmation email, a few at a time, which is why the task repeats until `done`.

A run is short when no opt-out is in progress, so the task stays on every day. If the user later chooses to read the replies
themself, each run stops at `INBOX_CHECK_OFF` and says so in one line; the user can delete the task.

The user approves the task: Claude can't schedule it alone. Where Claude can run a task on demand, offer to
run it once now: the user can approve its tools while they are there.

Once it exists, or if it can't be made, tell LowProfile: `lowprofile_report_email_setup` with `dailyCheck` `"set_up"`,
`"not_set_up"` or `"unavailable"`. The app's reminder then goes away, or says what is left.

Scheduled tasks need a paid Claude plan. Where they aren't available, say so in one line and suggest "Check my
email now" in the app, or saying "check my LowProfile inbox", every day or two.

The task needs Gmail's `search_threads` and `get_thread` (read tools, *Always allow* by default),
`lowprofile_check_in` and `lowprofile_check_inbox` on *Always allow*, and, for the label, Gmail's `list_labels`,
`create_label` and `label_thread` on *Always allow*; Gmail's other tools stay on *Always ask*. The task reads the mailbox of
the user's own account, not an added profile's ([inbox check](inbox-check.md#an-added-profile)). To stop
sending, the user pauses in the app's Settings; keep the task, so replies are still recorded.
