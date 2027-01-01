# Changelog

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
