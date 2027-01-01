# Tasks

A task is something only the user can decide for one broker's request: a broker wants a link opened,
more details, an ID document, or refused, opted out without deleting, or wrote something LowProfile
couldn't act on safely. The request waits until the user decides.

Routine replies settle four kinds without the user (the activation preview said so), when the broker
wrote in the request's own thread or from its own domain: a request for details gets `info_reply` (the
user's own details, in the first person; twice at most, and a third request is a task), a question
from a broker that says it has no record gets `record_reply` (asks it to confirm that; once), an opt-out
without deletion gets `deletion_reply`, and a refusal gets `reassertion_reply` (once each). A broker
whose form LowProfile submitted can ask for details too, and is answered the same way.

Some brokers can't find a person without one more detail, such as a LinkedIn URL. While the profile lacks it,
LowProfile sends that broker nothing and lists "Add your LinkedIn URL" with the tasks. The user adds it on the
Profile screen, and the request then goes by itself. Never make a detail up for them.

**The user decides tasks in the LowProfile app.** Claude gets counts only: `openTasks` in status, and
`needsYou` in `lowprofile_open`'s result, never which brokers they are or what they wrote. When the user
asks what LowProfile needs from them, or status `next` has `resolve_tasks`, call `lowprofile_open` (the
Overview screen lists every task under "Needs you"), and add one line at most. Each task's request
screen shows what the broker wrote, the options and, for a reply, the exact email; the user picks one and
confirms there. Never decide a task for them.

If the user asks what the options mean, in general:

- **Send a reply**: LowProfile replies in the broker's thread with its template, from the user's address.
- **Wait for the broker**: for example after the user opened a link, filled in a form, or replied
  themselves. Follow-ups resume.
- **Close it**: LowProfile closes the request with the outcome the user picks and sends nothing more.

An ID document is sensitive: never suggest sending one.

## A reply in the user's own words

LowProfile sends only its templates. If the user wants to answer a broker in their own words, they
write it in their own mail; Claude can help them word it when they paste or describe what the broker
asked. Never send it: at most leave a draft with Gmail's `create_draft` (plain text, no attachments,
sharing only what the first request contained unless the user chooses to add more), and tell the user
where it is. Then they choose "Wait for the broker" on the task in the app.
