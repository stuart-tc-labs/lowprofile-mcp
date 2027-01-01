# Onboarding

Setup happens in the LowProfile app, and takes the user three steps there: their details, starting, then a daily
inbox check. For a user who has already upgraded the first two are one: submitting their details starts
LowProfile, and the form says so.

Call `lowprofile_open`. Where Claude can display it, it opens the app on Get started: a short form for
the user's details, then the plan (how many brokers, and the exact email) and a **Handle for me** button, which starts
LowProfile. The user fills it in and presses it themselves (or, already upgraded, submits the form); that click is their consent, and
LowProfile records it.

When the app shows, add one line at most ("Fill this in and press Handle for me when you're ready") and stop.
Don't ask for the details in chat, and don't read the plan back: the app shows it, with the exact email. If they
ask what is still missing or how many brokers there are, `lowprofile_status` gives both in `setup`, and the
account's `address`. Ask them to make sure Claude's Gmail connector uses the Google account they connected.

Where the app doesn't show (the result is only JSON, as in a host without apps), say that LowProfile is
set up in its app in Claude, and stop. Never enter details or start sending for them.

## Who reads the replies

The plan asks who reads the brokers' replies. **Claude reads them** is the recommended choice, and needs Claude's
Gmail connector. With **I'll read them myself** (`inboxChecks: false`), LowProfile never sees a reply: it sends no
follow-ups, emails the brokers whose web form needs a mailed link, and ends many requests as `likely_complete` or
`not_confirmed`. The user looks for replies in Gmail and, on a broker's screen in the app, says what it wrote; for
one that asks for their details, the app can send LowProfile's reply. It is their choice
in the app, and they can change it in Settings. If they ask which to pick, say that reading takes much less work
from them.

## The daily inbox check

When Claude reads the replies, the app then shows setup's last step: a daily inbox check. Without inbox checks, follow-ups wait, and
so do web forms whose broker confirms by email. The user picks one in the app:

- **Set up a daily check**: sends "Set up the daily LowProfile inbox check.". Set it up
  ([scheduling](scheduling.md)). It needs a paid Claude plan.
- **I'll ask Claude myself**: the step goes away, and Claude checks when the user asks. That is the way on
  Claude's free plan.
- **I'll read the replies myself**: the choice above, made now.

It stays the user's choice: create the task only when they ask, in words or with that button. Once LowProfile has started,
say in two sentences that the daily check is the one step left in the app, and that replies then arrive over
days to weeks. Don't bring it up again unless they do. The step goes away by itself once a scheduled check
has run.
