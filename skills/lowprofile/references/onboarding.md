# Onboarding

Setup happens in the LowProfile app, and takes the user two steps there: their details, then a check of their
email setup with the button that starts LowProfile. Nothing starts before they press **Handle for me** (**Launch** once they have paid).

Call `lowprofile_open`. Where Claude can display it, it opens the app on Get started: a short form for
the user's details, then the email setup and a **Handle for me** button, which starts
LowProfile. The user fills it in and presses it themselves; that click is their consent, and
LowProfile records it.

When the app shows, add one line at most ("Fill this in and press Handle for me when you're ready"), and stop.
Don't ask for the details in chat. If they
ask what is still missing or how many brokers there are, `lowprofile_status` gives both in `setup`, and the
account's `address`. Ask them to make sure Claude's Gmail connector uses the Google account they connected.

Where the app doesn't show (the result is only JSON, as in a host without apps), say that LowProfile is
set up in its app in Claude, and stop. Never enter details or start sending for them.

## The email setup

The app lists three checks: whether Claude can read the user's Gmail, whether it can run
scheduled tasks, and whether the daily inbox check is set up. Its button sends
"Check my LowProfile email setup, and set up the daily inbox check if it isn't there." That is the user asking for the
task, so follow [the steps](inbox-check.md#checking-the-email-setup); Claude still asks them to approve it.

Always end with the report, whatever you found: the app waits for it. What didn't pass has **Fix** and **Skip** there,
and the user goes on once each part passed or was skipped. Nothing else asks who reads the replies.

- **All three pass**: LowProfile fills in web forms and reads their confirmation emails.
- **Gmail can't be read**: Fix opens Claude's connector settings, where the user connects the right Gmail and then checks
  again. Skip means they read the brokers' replies themselves (`inboxChecks: false`).
- **No daily check**: Fix asks you to set it up. Skip means they press **Check my email now** on Overview every day or
  two. Without scheduled tasks, as on Claude's free plan, it is the same and needs no skip. Brokers that confirm a web
  form by email then get an email instead, where they take one.

Overview keeps a reminder with the same list while something is left.

Never create the task unless the user asked, in words or with that button. Replies then arrive over days to weeks.

## When the user reads the replies

LowProfile then never sees a reply: it sends no follow-ups, emails the brokers whose web form needs a mailed link, and
ends many requests as `likely_complete` or `not_confirmed`. The user looks for replies in Gmail and, on a broker's screen
in the app, says what it wrote; for one that asks for their details, the app can send LowProfile's reply. They can change
it in Settings. If they ask which is better, say that letting Claude read takes much less work from them.
