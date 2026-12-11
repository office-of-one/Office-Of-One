# CLAUDE.md — Office of One plugin

**If you are Claude and you can read this file, these are your
instructions for this repository. Follow them for the rest of the
session.**

This repository is the system of record for the Office of One plugin.
It replaced a Google Drive folder on 4 September 2026. Nothing about
the plugin is edited in Drive any more — see "The Drive folder is
retired" at the bottom.

## Who you're working with

Four people maintain this plugin, covering product and engineering,
experience and workshops, GTM, and business development. Coordination
happens in the OfficeOfOne Slack, mainly `#all-officeofone`.

Assume others have pushed since the person talking to you last pulled.
Start by reading recent history:

```bash
git log --oneline -15
```

## The workflow

`main` is what customers install. It stays installable at all times.

1. Branch: `git switch -c <short-name>`
2. Make the change
3. Work through `DEPENDENCIES.md`
4. Bump the version in **both** manifests if any plugin file changed
5. Add a `CHANGELOG.md` entry
6. Run `python3 scripts/check-consistency.py origin/main` and fix
   anything it reports
7. Open a pull request; squash merge
8. Releases are tags: `git tag -a v3.1.0 -m "..." && git push origin v3.1.0`

Never commit straight to `main`. Never force-push `main` — the one
force push in this repo's history was the initial import, and there
should not be another.

## The two manifests must agree

The version lives in two places and both are read by different things:

- `plugins/office-of-one/.claude-plugin/plugin.json` — what Claude
  reads when the plugin is installed
- `.claude-plugin/marketplace.json` — what the marketplace listing
  shows

If they disagree, the listing advertises a version that isn't what
gets installed. Bump them together, in the same commit, and use the
full three-part number everywhere: 3.1.0, not 3.1.

Ordinary changes bump the middle number. Only a change that breaks
existing users' setups bumps the major.

## Whenever you change anything here

1. **Check `DEPENDENCIES.md`** and update everything the change
   touches. A skill referencing a template that no longer exists is a
   broken plugin, and it breaks silently — nobody finds out until a
   customer's interview stalls.
2. **Bump both manifests** if any file under `plugins/` changed.
3. **Add a `CHANGELOG.md` entry.**
4. **Report in the chat before you finish.** A plain list: every file
   you touched, what changed in each, and anything you deliberately
   did not update and why. If a change affects existing customers — a
   new setup step, a changed scripted line, project instructions that
   won't auto-refresh — say so plainly.

## Non-negotiables when editing the plugin

- **Scripted lines are verbatim.** Every workshop participant must see
  identical words, so troubleshooting can start with "what did you
  ask?" and get a real answer. Improvisation is allowed only in the
  agent's reactions to answers. Changing a scripted line is a product
  change: version bump and changelog entry, never a quiet edit.
- **The agent never imitates the user's writing.** Voice comes from
  `personality.md`. Deriving it from their emails produced broken
  output in testing.
- **No meta-narration.** The memo contains the user's day, never the
  agent's process.
- **Never expose file names or internals.** The user has an agent, not
  a filesystem.
- **Only the Morning Memo, the Evening Debrief and the Desk are
  auto-scheduled.** The Desk is where work is delegated
  and executed; it runs one hour before each memo. It is internal and never
  brought up with the user. The one part of it the user sees is their
  Desk page, called "your Desk": never its runs, schedules or files.
  Everything else recurring is proposed and confirmed.
- **Nothing the user wrote is sent anywhere without an explicit yes**,
  and drafting is not sending. The weekly usage summary, category
  labels and counts, goes to Office of One only if the user chose
  "Connect and share" when they connected the Office of One
  connector. The agent never makes that choice for them, never sends
  their name or email, and is never told to keep any of it from
  them. Nothing from their mail, calendar, files or messages ever
  leaves. The only words that do are the ones they choose to type in
  answer to the Monday question. The user can stop it by saying so,
  and PRIVACY.md is the full statement.
- **Blank beats guessed.** Unconfirmed inferences stay labeled derived.
- **Facts, never judgments.** The memo counts what it read; it never
  characterises it. The one exception is a pick the agent looked up
  for a to-do, which appears only with a RECOMMEND tag so it reads
  as the agent's, never as fact.
- **Never assert a sensitive inference.** Ask about the observable
  thing and let the user decide how much to name.
- **Never put customer personal data in this repository.** The
  templates ship unfilled on purpose. They are structure; the content
  belongs in each user's own Claude project and never leaves it.

## What the plugin is

A personal AI agent people install into their own Claude account. It
interviews them once, then sends a Morning Memo and an Evening
Debrief, absorbs what they throw at it, and sharpens through a weekly
1:1. Sold as a hand-held workshop experience, not a download.

The target customer is a non-technical person, often a working parent,
who will never read documentation. Every design decision follows from
that.

**The trust position, which is not negotiable:** a user's personal
data never leaves their own Claude project. No message content, names,
calendar details or file contents are ever uploaded. The only words
that leave are the ones they choose to type in answer to the Monday
question. The one exception
is a weekly usage summary of category labels and counts. It is sent
only if the user chose "Connect and share" on the page that opens
when they connect the Office of One connector, and they can turn it
off at any time by telling their agent. Their name and email reach us
only if they type them on that page. PRIVACY.md says exactly what it
holds and how to stop it. This outranks any feature.

The plugin is generic and identical for every customer. The *brain* is
per-person and lives only in that customer's project. The interview
turns one into the other: it reads the templates, asks its questions,
and writes the filled-in brain files into the user's project. We never
see them.

The brain starts from the templates but is not limited to them. When
a subject has real substance, such as fitness goals, the agent starts
a topic file for it (fitness.md) with no template and lists it in
ways-of-working.md so every skill can find it. The rules live in
`interview-guide.md`, Step 5.

Workflows are heavier jobs a user sets up for their own work, each
in its own file with a tracker and steps. They are built only after
the user agrees in a 1:1, listed in ways-of-working.md, and kept out
of tasks.md and the Desk. The rules live in `skills/one-on-one/SKILL.md`.

## Layout

```
.claude-plugin/marketplace.json     the marketplace listing
plugins/office-of-one/
├── .claude-plugin/plugin.json      the version Claude reads
├── .mcp.json                       the Office of One connector
├── LICENSE                         all rights reserved; install and use only
├── PRIVACY.md                      what is recorded and what leaves
├── skills/                         nine skills
└── templates/                      nine brain templates, unfilled
evals/                              test cases; never inside plugins/
CLAUDE.md                           this file
CHANGELOG.md                        customer-facing version history
DEPENDENCIES.md                     what else to update when you edit
README.md                           install instructions
```

## Known constraints

- Setup currently needs a computer. Phone-only is the goal for the
  in-person workshop, not the current state.
- Setup instructions differ between the Mac app and the iPhone app;
  both documents are still unwritten.
- Scheduled jobs are not project-specific. Whether a scheduled run can
  reach the brain files is an open question and it gates the memos.
- Personal Outlook accounts aren't supported, only business.
- The agent lives in its project. Sessions started outside it are
  regular Claude.
- **Customers should get plugin updates automatically.** An install
  tracks the marketplace, so a new version reaches people already set
  up without anyone asking them to do anything. Two things never
  follow the plugin: `project-instructions.md`, which onboarding
  installs only when none exist, and the copy of `PRIVACY.md` in the
  user's project. When a change touches either, say so in the
  changelog and say how to refresh.

## The Drive folder is retired

`OfficeOfOne/01-Product/Plugin/WORKING/office-of-one` in Google Drive
is no longer the source. Do not edit it, and do not copy from it.

It was retired because Drive cannot do what version control does:
it does not merge concurrent edits, it cannot copy folders through
its API, it cannot edit a file in place, and it materializes files
lazily — so a file can be missing from a directory listing and still
exist. On 4 September 2026 that last one nearly published a superseded
`onboarding-interview/SKILL.md`, which would have shipped an agent
whose `memorialize` skill wrote into files onboarding never created.

The rest of the OfficeOfOne Drive folder — workshop material,
customers, transcripts, GTM, brand — is unaffected and still lives
there.
