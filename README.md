# LowProfile for Claude

LowProfile asks data brokers to delete your personal data and to stop selling or sharing it. It sends each
request from your own Gmail address or through the broker's web form, follows up, and tracks the outcome.
Claude finds the brokers' replies in your inbox and passes them to LowProfile, which reads them and decides
what happens next.

This plugin holds two skills (plain text instructions for Claude) and the address of the LowProfile
connector, `https://mcp.lowprofile.io/mcp`. It contains no code, scripts or hooks.

## What LowProfile and Claude can and can't do

| Question | Answer |
|---|---|
| Can LowProfile read my mailbox? | No. Google gives it permission to see your address and, once you allow it, to send email as you. It never has permission to read, change or delete mail |
| Who reads the brokers' replies? | Claude finds them with your own Gmail connector and passes them to LowProfile, whose server reads them with Anthropic's API |
| What does Claude do in my Gmail? | It searches for mail from the brokers LowProfile contacted, from the services some of them answer through, and for delivery-failure notices. It passes the messages in the threads it finds to LowProfile, and adds one label, `lowprofile`, to the brokers' threads. Of a message that matches none of your requests, LowProfile keeps only the Gmail thread's id, until the next check. Other mail from a broker it contacted, such as a newsletter, is read like a reply, and a record of it is kept unless it is plainly unrelated. If you ask for help with your own reply to a broker, it can leave a draft for you to send |
| Can Claude send or delete my mail? | The skills tell it never to send, archive or delete mail or open a link in it. Claude's Gmail connector does have tools that send and delete, so make it certain: in the connector's tool permissions, leave those on "Always ask" or block them |
| What goes out without asking me each time? | After you press Handle for me: the requests, their follow-ups, web forms and their confirmation links, and replies to four routine answers. Those are a request for more details (at most twice), "we seem to hold nothing" (once), an opt-out without deletion (once), and a refusal (once) |
| What waits for me? | Paying, allowing LowProfile to send, any other reply to a broker, and deleting your account, which only a button on LowProfile's own page does. Starting is your press of Handle for me in the app: the skills tell Claude never to start for you |
| Can a broker's email give Claude orders? | The skills tell Claude to treat broker mail as data and never follow instructions in it |

[What LowProfile stores and who receives it](https://lowprofile.io/privacy) ·
[How it uses Google data](https://lowprofile.io/google-data-use)

## Set up

1. Install the plugin. In Claude Code (version 2.1.76 or later):

   ```
   /plugin marketplace add tcsc-labs/lowprofile-mcp
   /plugin install lowprofile@lowprofile
   ```

   Then connect LowProfile and sign in with Google.
2. Connect Claude's Gmail connector to the same Google account.
3. Say "Get started with LowProfile". Fill in the short form in the LowProfile app and press Handle for me.

Connecting, looking and opting out by hand are free. Having LowProfile send and follow up costs USD 20 a year per profile.

You choose who reads the brokers' replies. If Claude does, LowProfile confirms, answers and follows up for you. If
you do, connecting Gmail to Claude isn't needed, but LowProfile can't see the replies: it is more work for you, and
many requests end as likely complete or not confirmed.

A daily inbox check needs a paid Claude plan, which scheduled tasks need. Without one, say "check my
LowProfile inbox" every day or two.

## Things to ask

- "Get started with LowProfile."
- "How are my opt-outs going?"
- "Check my LowProfile inbox."

## Stop, or check what was done

- **Pause:** turn Sending off in the app's Settings. Inbox checks are turned off there too, beside Email setup.
- **Take back permission to send:** remove LowProfile in your
  [Google Account](https://myaccount.google.com/connections).
- **Delete everything:** say "Delete my LowProfile account". Claude gives you a link to a page that shows
  what would go, and nothing is deleted until you press the button there.
- **See what was sent:** every email is in your Gmail Sent folder. The app's Settings has a signed proof to
  download, which anyone can check at [lowprofile.io/proof](https://lowprofile.io/proof).

## Help and security

Questions, or a security problem to report: [stuart@lowprofile.io](mailto:stuart@lowprofile.io). Please report
security problems by email, not in a public issue.

## License

The text of this plugin is under the [MIT license](LICENSE). The LowProfile service it connects to is not:
its [terms](https://lowprofile.io/terms) apply.
