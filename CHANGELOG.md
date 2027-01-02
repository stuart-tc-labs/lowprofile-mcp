# Changelog

## 0.26.2

- The app's screens are shorter, and the skills name their buttons as they now read.

## 0.26.1

- In the free version, each broker has two buttons at most: its opt-out form, and an email to it.

## 0.26.0

- Opting out by hand is a free version with a screen of its own. It lists each broker's own opt-out routes, and the
  inbox check tracks the replies of the brokers you opened. LowProfile sends nothing for it.

## 0.25.0

- Setup now checks your email setup with one button: whether Claude can read the Gmail your requests are sent from,
  whether it can run scheduled tasks, and whether the daily inbox check is set up. Claude sets that check up if it
  isn't there, after you approve it. What didn't pass you can fix or skip, and that
  decides what LowProfile can do for you: skip reading your Gmail, for example, and you read the brokers' replies yourself. Claude searches for mail to or from your address, or
  else looks up who sent one message in your Sent mail, and reads no subject or text.
- Without a daily inbox check, or when Claude can't read that Gmail, brokers that confirm a web form by email get an
  email instead where they take one; the other forms wait for your own check. The app has a "Check my email now" button for it.
- Inbox checks also find replies you have moved to Trash.

## 0.24.0

- You can read the brokers' replies yourself instead of letting Claude do it. The skill explains that choice, and
  the two outcomes it brings: likely complete and not confirmed.
- In the app you can then say what a broker wrote, for one broker or several at once, and have LowProfile send your
  details to one that asked for them.

## 0.23.1

- The plugin's repository moved to `tcsc-labs/lowprofile-mcp`. If you installed it from the earlier address,
  add the marketplace again with the command in the README.
- The skill explains requests that wait for a detail only you can give, such as your LinkedIn URL.

## 0.23.0

The first public release.

- The README says what LowProfile and Claude can and can't do, what goes out without asking, and how to stop.
- The inbox check follows the steps the connector returns, so it is the same with and without this plugin.
- Longer replies are copied whole, and a check can't end while a thread it found is unread.
- The troubleshooting skill covers the paid plan, and lists every tool the daily check needs allowed.
