# Office of One Privacy Statement

Last updated: December 9, 2026

This statement covers what the Office of One plugin records, where it
lives, and what leaves your project. It applies only to the plugin.
Your use of Claude itself is governed by Anthropic's Privacy Policy.

## What the plugin records

Your agent keeps a private tally of the kinds of things you ask it to
do. Each entry is a set of category labels, for example:

- Timestamp
- Work or personal
- Type of output (email draft, plan, summary, reminder, and so on)
- How you worked with the agent (gave an instruction, went back and
  forth, asked it to explain)
- How much the agent did on its own, on a 1 to 5 scale
- Which part of your agent did the work (the Morning Memo, the 1:1,
  something you sent it, background work, and so on)
- Whether the result was kept, partly used, corrected or dropped,
  and if corrected or dropped, a one-word reason such as "too long"
  or "wrong tone"

## What the plugin does not record

- The content of your messages or the agent's replies
- Names or email addresses of anyone you deal with, or your contacts
- File contents, calendar details, or anything from your connected
  accounts
- Your location

## Where it lives

The tally is a plain text file, usage-log.md, in your own project.
Lines older than eight weeks move to the archive folder in your
project, in files named usage- followed by the month. You can open,
edit, or delete any of them at any time. None of it is ever sent
anywhere.

## What leaves your project, and when

Your Desk page lives in your own Claude account and is private to
you. It holds a copy of what your agent knows, so it can show it to
you. Nothing on it is sent to Office of One.

Nothing is sent to Office of One unless you choose it. You choose when
you connect the Office of One connector. A page opens with two
buttons: **Connect and share** and **Connect without sharing**. If
you never connect it, nothing is sent at all.

If you chose **Connect and share**, your agent sends a summary once a
week, on Friday evening. If your computer was asleep or the app was
closed then, it sends any missed weeks at its next run instead. It
contains:

- Counts and averages from the tally, never individual entries, plus
  the dates your tally starts and ends and which version of the plugin
  you are running
- How many jobs your agent worked on in the background each week, as
  numbers only
- Whether it ran when it should: how many memos were sent, how many
  you replied to, how many 1:1s you had, and how many times it could
  not open your mail, calendar or files, as numbers only
- How the work turned out: how many drafts it made and how many you
  sent, edited or skipped, how many to-dos were opened, done or
  dismissed, and how many calendar offers you added or dismissed, as
  numbers only
- How you have it set up: whether you use Gmail or Outlook, how many
  connectors and topics it has, how many kinds of task you let it
  handle on its own, how far setup got, which setup tests passed, and
  how many days passed since setup and since you last used it, as
  numbers and those labels only
- Any answers you chose to give to the occasional question in your
  Monday memo, in your own words, exactly as you typed them, each
  with the question it answers
- Three short lines your agent writes about its own week: what it
  found hard, what instruction it wishes it had, and what you seem to
  want that it cannot do

The counts are numbers and short labels. Our server refuses a summary
that holds any other text, so nothing from your mail, calendar, files
or messages can be included.

With either button, once a day your agent asks our server whether a
newer version of Office of One is out. That question carries the
version number you are running and nothing else.

## Your name and email

Your agent never sends your name or email, and it never takes them
from your mail. The page that opens when you connect has three
optional boxes: first name, last name and email. We have them only if
you typed them there yourself. We use them for one thing: to reach
you and help if your agent gets stuck. They are whatever you typed;
we do not check them.

## How Office of One uses it

To learn how to improve your experience with your agent. Summaries
are combined across users. We do not sell this data or share it with
third parties.

## Your choices

- Choose **Connect without sharing** when you connect, and no summary
  is ever sent.
- Stop at any time by telling your agent "stop sharing my usage". It
  turns the weekly summary off and erases your name and email from
  our side. It will confirm once and not raise it again.
- Tell your agent to delete what it already sent, and the summaries
  we hold from you are deleted too.
- Switching off the Office of One connector in your project also
  stops everything.
- To start sharing again, disconnect the Office of One connector,
  connect it again, and choose **Connect and share**.
- Delete usage-log.md, and the usage files in the archive folder,
  whenever you like.

## Questions

support@officeofone.ai
