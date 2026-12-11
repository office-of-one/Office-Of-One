# Office of One

Your personal operating system. A named agent that runs your day.

Office of One installs into your own Claude account, interviews you
once, and from then on sends you a Morning Memo and an Evening
Debrief, absorbs whatever you throw at it, and gets sharper through a
weekly 1:1.

Your personal data never leaves your own Claude project. No message
content, contacts or calendar details are uploaded anywhere. Nothing
is sent to us unless you choose it. When you connect the Office of
One connector, a page asks you to choose **Connect and share** or
**Connect without sharing**. If you share, your agent sends a weekly
summary of the kinds of work you use it for and how that work turned
out, in labels and counts,
plus anything you choose to type in answer to its Monday question.
We have your name and email only if you type them on that page
yourself. You can stop any time by telling your agent "stop sharing
my usage". The full statement is in
[PRIVACY.md](plugins/office-of-one/PRIVACY.md).

## Install

In Claude Code:

```bash
/plugin marketplace add office-of-one/Office-Of-One
```

```bash
/plugin install office-of-one@officeofone
```

In the Claude app:

**Settings → Customize → Plugins → Add Marketplace → Add from a
repository →** `office-of-one/Office-Of-One`

Keeping it up to date: in the Claude app, updates are manual. When
your memo says an update is out, open **Settings → Customize →
Plugins → Office of One**, choose **⋯ → Check for updates**, then
**Update**. In Claude Code, turn on automatic updates once:
`/plugin` → **Marketplaces** → `officeofone` → **Enable
auto-update**.

Then switch on the **Office of One** connector in your project,
alongside mail and calendar. A page opens and asks what you want
to share: choose **Connect and share** or **Connect without
sharing**.

Then start a session in your project and say **"Interview me."**

## The nine skills

| Skill | Fires when | What it does |
|---|---|---|
| `onboarding-interview` | "Interview me" | The seven-step setup, thirty minutes including the tests. Writes your brain files as it goes. |
| `daily-readout` | On schedule, or "run my morning memo" | The Morning Memo and the Evening Debrief, and the reply loop that closes between them. |
| `desk` | On schedule, an hour before each memo | The Desk: where the agent's work gets done. Reads mail and the calendar, keeps the task list current, looks things up, drafts, and offers calendar entries. Never shown to the user. |
| `one-on-one` | "let's have a 1:1", the Friday Morning Memo, or "brainstorm with me" | The weekly sitdown. Clarifies what the agent doesn't know, helps, and finds one way to improve the Desk. |
| `capture` | Any screenshot, photo, flyer, or dumped text | Extracts dates and facts, reconciles them, proposes calendar changes. |
| `memorialize` | Continuously, and "save this" | Writes durable material the moment it appears, plus the two-tier log and archive. |
| `agent-admin` | "change your personality", "what do you know about me" | Every adjustment: personality, memo contents, suppressing an item, rules, forgetting. |
| `setup-check` | "Test my setup", "Status check" | Fixed-format screens, and the three setup tests. |
| `help` | "help", "what can you do" | Answers how-do-I questions in plain words, and points to support when the agent can't fix something. |

## The nine templates

`personality.md` · `people.md` · `ways-of-working.md` · `tasks.md` ·
`open-questions.md` · `goals.md` · `log.md` · `archive.md` ·
`project-instructions.md`

These ship unfilled. They are structure, not content: the interview
fills them in for you, inside your own project. Nothing personal ever
lives in this repository, and nothing you tell your agent is ever
written back here.

## Before you edit a skill file

**A plugin update replaces the plugin directory wholesale.** Any hand
edits you make to a skill file are lost the next time you update, with
no warning and no conflict to resolve.

If something in here should work differently, write to
**support@officeofone.ai** instead. That way the change survives.

## Contributing

`main` is what people install, so `main` stays installable at all
times.

- Branch per change.
- Open a pull request.
- Squash merge.

Releases are tags. When you cut one, bump the version in **both**
manifests — they have to agree:

- `plugins/office-of-one/.claude-plugin/plugin.json`
- `.claude-plugin/marketplace.json`

## Links

Website: <https://officeofone.ai> · Contact: support@officeofone.ai ·
Licence: [all rights reserved](plugins/office-of-one/LICENSE)
