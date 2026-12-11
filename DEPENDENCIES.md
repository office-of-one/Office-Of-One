# Dependency map

What else has to change when you change something. Check this before
you call an edit done.

A skill referencing a template that no longer exists is a broken
plugin, and it breaks silently — nobody finds out until a customer's
interview stalls.

---

# Counts and numbers live in several files at once

This is the most reliable way to leave the plugin inconsistent. A
number stated in prose appears in three or four files, and fixing one
feels like finishing.

Examples that have already been wrong at least once:

- the number of skills (seven, now eight)
- the number of onboarding steps (six, now seven)
- the length of the live interview (20 minutes, now 30)
- the version, which lives in **two** manifests

When you change a count, search the whole repo for the old number
written as a word AND as a digit before you call it done:

```bash
git grep -niE '\b(seven|eight|7|8)\b' -- plugins/
```

Unlike Drive's search, `git grep` sees every tracked file immediately.
A search that returns nothing here actually proves something.

---

# What depends on what

## skills/onboarding-interview/interview-guide.md

The scripted lines customers actually hear. Changing these ripples
furthest.

- `skills/onboarding-interview/SKILL.md` — if a step was added,
  removed or renamed, the procedure referencing it must match
- `skills/onboarding-interview/progress-template.html` — if step
  names, the number of steps, or the labels changed
- `CLAUDE.md` — the onboarding sequence

## Topic files

Brain files the agent starts on its own when a subject has real
substance, such as fitness.md. They have no template. The rules
live in `interview-guide.md`, Step 5, and every topic file is listed
in the Topic files section of `templates/ways-of-working.md`.

If you change those rules, check everything that reads or writes
topic files:
- `skills/onboarding-interview/SKILL.md` — Step 5, finish, resume
- `skills/memorialize/SKILL.md` — routing and forgetting
- `skills/daily-readout/SKILL.md` — what the memos read
- `skills/one-on-one/SKILL.md` and `skills/agent-admin/SKILL.md`
- `templates/project-instructions.md` — existing users need a
  manual refresh

## Workflow files

Heavier jobs a user sets up, each in its own file with no template.
The rules live in `skills/one-on-one/SKILL.md`, and every workflow is
listed in the Workflows section of `templates/ways-of-working.md`.

If you change those rules, check everything that touches workflows:
- `skills/daily-readout/readout-format.md` — kept out of the to-do
  list, one Getting ahead line per run
- `skills/desk/SKILL.md` — never works them; reads a tracker only to
  recognize who is in it
- `skills/memorialize/SKILL.md` — never starts one
- `templates/project-instructions.md` — the map; existing users need
  a manual refresh

## desk-page/

The user's Desk page (desk.html, capabilities.json), its data
contract (data-contract.md) and the seed recipe (seed.md).

- `skills/onboarding-interview/SKILL.md` step 8 publishes and seeds
  it; step 10 opens it and says the Desk line in `interview-guide.md`
- `evals/desk-page/` — the render test loads desk.html directly; run
  `node evals/desk-page/render-test.js` after any page change
- `skills/desk/SKILL.md` steps 1b and 4b read the page back before
  each sweep and write it out after, following `data-contract.md`
  and `seed.md`, and keep its drafts in step with the mail drafts
- A change to `data-contract.md` must be matched in `seed.md`,
  desk.html and the desk skill's steps 1b and 4b, and in its weekly
  roll-up where that counts the page's fields
- `evals/desk-sync/` — the read back and the draft cleanup; its
  `page-state.json` must follow `data-contract.md`
- `PRIVACY.md` says the page is private to the user
- The "Desk page:" line under Housekeeping in the user's
  ways-of-working.md holds its url. Onboarding writes it only once a
  page exists; the template must never ship a placeholder for it,
  because every reader treats the line as "a page exists". The desk
  skill's weekly cleanup keeps it
- `templates/tasks.md` — each item's `page:` line holds its to-do's
  doc id: seed.md writes `L<n>` at setup, step 4b writes `D…` ids,
  step 1b matches by it
- `templates/goals.md` — seed.md and step 4b put only the "A year
  from now" goals on the page; renaming that heading breaks both
- `templates/project-instructions.md` — says what the user may hear
  about their Desk and where its link is

## skills/onboarding-interview/SKILL.md

- `interview-guide.md` — every scripted line it references must exist
- `templates/` — **every brain file it writes must exist as a
  template, and every template must actually be installed.** A
  template that exists but is never installed is a skill writing into
  nothing. This was a real bug: `log.md` and `archive.md` shipped as
  templates before onboarding installed them. The one exception is
  topic files (fitness.md and the like), which have no template by
  design; see "Topic files" above.
- `skills/setup-check/SKILL.md` — Step 6 calls it for the three tests
- `CLAUDE.md` — the skills table, if trigger or purpose changed

## skills/daily-readout/SKILL.md and readout-format.md

`readout-format.md` owns structure and wording; `SKILL.md` owns
procedure and points at it. If they disagree, `readout-format.md`
wins, and that is stated in both.

- `templates/personality.md` — voice, greeting, sign-off
- `templates/ways-of-working.md` — schedule, the Topic files list,
  memo format overrides
- `templates/tasks.md` — the ledger: the numbering replies resolve
  against, tags, thread pointers and last-shown dates
- `skills/one-on-one/SKILL.md` — the Friday memo invites it
- `skills/setup-check/SKILL.md` — its Morning Memo test calls the
  test run, which sends a real memo by email
- The Desk runs one hour before each memo. Changing a memo time
  anywhere (onboarding, setup-check, agent-admin, the setup
  template) means moving its Desk task with it

## skills/desk/SKILL.md

The Desk: the scheduled run that does the work. Owns the run's steps,
working the list, the finish check, the RECOMMEND / DRAFTED / LET'S
TALK tag definitions, and when to research, draft or offer a
calendar entry.

- `templates/tasks.md` — the ledger it reads and writes
- `templates/ways-of-working.md` — run times, switched-off connectors,
  topic files, and the onboarding sweep time the first run reads from
- `skills/daily-readout/SKILL.md` — the memo run checks the Desk ran,
  and the test run uses its steps 1 to 3
- `skills/daily-readout/readout-format.md` — Getting ahead lines and
  the tag markers it points to
- `skills/onboarding-interview/SKILL.md` and `skills/setup-check/SKILL.md`
  — the scheduled tasks The Desk - Morning and The Desk - Evening run
  this skill
- `skills/agent-admin/SKILL.md` — moves the matching Desk task with a memo
- `desk-page/data-contract.md` and `desk-page/seed.md` — steps 1b and
  4b read and write the user's Desk by them, and only when
  ways-of-working.md has the "Desk page:" line onboarding writes.
  The test run's "steps 1 to 3" include step 1b
- The weekly roll-up (Friday evening, or the next Desk run if that
  one was missed) reads `usage-log.md`, `usage-desk.md`,
  `usage-memo.md`, `usage-submissions.md`, `survey.md` and
  `usage-pending.md`, the Usage sharing lines in
  `templates/ways-of-working.md`, and the user's Desk page by
  `desk-page/data-contract.md`, and writes `usage-summary.md`. None
  of the usage files ship as templates; each is created in the
  user's project. `usage-memo.md` is written by
  `skills/daily-readout/SKILL.md` (step 5 and Replies); the Setup
  step, Setup tests and First memo lines by
  `skills/onboarding-interview/SKILL.md`,
  `skills/setup-check/SKILL.md` and `skills/daily-readout/SKILL.md`.
- Every number the roll-up sends must also be named in `PRIVACY.md`
  ("What leaves your project") and on the consent page in the
  connector repository (`src/oauth.ts`). Add a key in one place,
  add it in all three. If a Desk page field the roll-up counts by
  (createdAt, sentAt, edited, skippedAt, doneAt, doneBy, calsugg
  status and at, settings/trust) is renamed, change the roll-up.
- The roll-up states the plugin version in prose. `scripts/check-consistency.py`
  fails the build if it drifts from the manifests, so bump it with them.
- The weekly cleanup and archive (Friday evening, or the next Desk
  run if the Last cleanup line in `templates/ways-of-working.md` is
  more than seven days old) checks every markdown file in the
  project against its job, moves misplaced lines to their file,
  and moves old material word for word into the `archive/` folder
  by the rules in `skills/desk/SKILL.md`. Change what a file may
  hold, in its template header or in the memorialize routing, and
  change the cleanup's rule for that file too. Change how long
  something stays before it is archived, and change the template
  header that states it (`log.md`, `tasks.md`, `open-questions.md`,
  `archive.md`) and `PRIVACY.md` for the usage files.
- `archive/` is read back by `skills/memorialize/SKILL.md`
  ("Reading the record back") and the recall line in
  `templates/project-instructions.md`. Forgetting deletes from it
  in memorialize and `skills/agent-admin/SKILL.md`.
- The roll-up reads Usage first entry and First win after from
  Housekeeping once old usage-log.md lines are archived.

## skills/daily-readout/agent-comms-style.md

How everything the agent writes looks: write-ups for the user and
emails drafted as the user. What to research, draft or tag lives in
the desk skill.

- `skills/daily-readout/readout-format.md` — shares the colors and
  typography; change them in both
- `skills/daily-readout/SKILL.md` and `skills/desk/SKILL.md` — must
  point at it, or the rules are never read
- `templates/personality.md` — voice, which this file never overrides

## skills/one-on-one/SKILL.md

- `templates/open-questions.md` — the pool it draws from
- `skills/daily-readout/readout-format.md` — the Friday reminder at the top of the memo that
  invites it

## templates/personality.md

Read by nearly everything the agent says.

- `skills/daily-readout/readout-format.md` — voice, greeting, sign-off
- `skills/agent-admin/SKILL.md` — the fields it lets users change
- `skills/onboarding-interview/SKILL.md` — the default name fallback
- `CLAUDE.md` — if the default voice or agent name changed

## Any template file

- Every skill that reads or writes it. Search before renaming:
  ```bash
  git grep -n 'open-questions.md' -- plugins/
  ```
- `CLAUDE.md` — the brain templates list

## templates/project-instructions.md

Special: it is installed into a customer's project during onboarding,
and **a plugin update does NOT change it for existing users**, because
onboarding only installs it if it isn't already present.

- If you change it, say in `CHANGELOG.md` that existing users need a
  manual refresh, and say how.

## templates/goals.md

Where the user is going. Written by the goal question in Step 5,
updated in the 1:1, read by everything that decides what to work on.

- `skills/onboarding-interview/interview-guide.md` — the goal question
  and where its answer goes
- `skills/onboarding-interview/SKILL.md` — installs it and asks the
  question second, after Yesterday
- `skills/one-on-one/SKILL.md` — asks the question when the file is
  empty, ties the suggestion to a goal, and the monthly "still the
  goals?" check
- `skills/desk/SKILL.md` — reads it and works goal-linked items first
- `skills/daily-readout/readout-format.md` — a goal-moving to-do can
  be a priority
- `templates/open-questions.md` — a partial goal ranks above everything

## The "touches" line

Every item in `tasks.md` carries what it connects to, written by
`skills/memorialize/SKILL.md` and the Desk's reconcile step, kept in
`templates/tasks.md`, and read by the memo's Getting ahead and Worth
knowing rules and the 1:1's organic questions. A guessed link goes to
`open-questions.md`, never onto the item. A line in `people.md` never
carries one; the weekly cleanup removes any it finds. Change the rule in
one place and check the other five.

## templates/people.md

One line per person. The bar for who gets a line, and what stays
off it, is stated in five places, and the weekly cleanup enforces it:
- `templates/people.md` — the header
- `skills/memorialize/SKILL.md` — the routing
- `skills/capture/SKILL.md` — step 4
- `skills/onboarding-interview/interview-guide.md` — Step 5 routing,
  and D13's answers go to the Small things section
- `skills/desk/SKILL.md` — the cleanup's people.md rule
Change the bar in one and change the others.

## PRIVACY.md

The statement customers read. It must match what actually happens. If
you change what is logged, what is sent, when it is sent, or how to
turn it off, change it here too, in:
- `templates/project-instructions.md` — what gets logged
- `skills/desk/SKILL.md` — what is sent and when
- `skills/agent-admin/SKILL.md` — turning it off
- `skills/onboarding-interview/SKILL.md` — the copy into the project
- `skills/daily-readout/readout-format.md` — the Monday question, whose
  answers leave in the user's own words
- `templates/ways-of-working.md` — the tally and survey lines
- the consent page in the connector repository (below) — it must list
  the same things, in the same words where it can

Onboarding copies this file into the user's project, so an old copy
stays behind in every existing project.

## .mcp.json

Registers the Office of One connector under the server name
`officeofone-telemetry`, at
`https://connect.officeofone.ai/mcp`. It must
sit at the plugin root, beside `.claude-plugin/`, and every entry
needs a `type`. A `url` with no `type` is read as a stdio server and
skipped.

The server is not in this repository. Its code is private, in
`suntech15/office-of-one-connector`, and it runs on Cloudflare Workers.
It signs users in with OAuth: when a user connects, a page asks them
to choose **Connect and share** or **Connect without sharing**, and
optionally to type their name and email. That page is where consent
is given. Nothing in the plugin can give it for them.

The tools, and where each is called:
- `latest_version` — `skills/desk/SKILL.md`, The Desk - Morning
- `sharing_status` — `skills/desk/SKILL.md` before every send, and
  `skills/agent-admin/SKILL.md` when the user asks what is shared
- `submit_summary` — `skills/desk/SKILL.md`, the weekly roll-up
- `stop_sharing` — `skills/agent-admin/SKILL.md`

No tool takes an install ID, a key, a name or an email, and no tool
turns sharing on. If a skill ever needs one of those, the design has
gone wrong: stop and ask.

`submit_summary` takes numbers and short labels only and refuses
anything else. If you add a count to the roll-up in
`skills/desk/SKILL.md`, it needs no server change as long as it is a
number or a map of labels to counts. If you want to send anything
else, change the server, `PRIVACY.md` and the consent page first.

These all describe what is shared; change them together:
`PRIVACY.md`, `README.md`, `CLAUDE.md`, the Sending it section of
`skills/desk/SKILL.md`, item 9 of `skills/agent-admin/SKILL.md`, the
privacy line in `skills/onboarding-interview/interview-guide.md`, the
last rule in `skills/setup-check/SKILL.md`, the Usage sharing section
of `templates/ways-of-working.md`, and the consent page.

`latest_version` reads the version in `.claude-plugin/marketplace.json`
on `main` from GitHub, so a release reaches the check as soon as it
merges. The update steps in the Desk's version check and in
`README.md` name the same menus; change both together.

Changing the URL means every connected user has to connect again.
Changing the server name means changing it in every skill above.

The first server, `telemetry.officeofone.ai`, is retired. No version
from 3.56.0 on calls it, and it must never be brought back.

## .claude-plugin/plugin.json listing fields

Besides the version, `plugin.json` carries what the Anthropic
directory shows: `displayName`, `description`, `author`, `homepage`,
`repository`, `license`, `keywords`, `documentationUrl`, `supportUrl`
and `privacyPolicyUrl`. `.claude-plugin/marketplace.json` repeats the
description, author, licence, keywords and repository; keep the two
in step.

- `license` is `LicenseRef-Office-of-One`, meaning the text in
  `plugins/office-of-one/LICENSE`. Change both together.
- `privacyPolicyUrl` points at `PRIVACY.md` on `main`. If the privacy
  statement moves to the website, change the link.
- `name` is permanent once the plugin is listed. Never change it.

Check with `claude plugin validate ./plugins/office-of-one --profile
directory`.

## Adding, removing, or renaming a skill

- `CLAUDE.md` — the skills table AND the count stated in prose
- `README.md` — the skills table AND the count
- `skills/help/SKILL.md` — the plain-language capability list users
  are shown
- `skills/setup-check/SKILL.md` — if it should appear in the status
  screen or the three tests

## Changing a user-facing name

The two names users see are **Morning Memo** and **Evening Debrief**.
Find every occurrence before changing either:

```bash
git grep -n 'Evening Debrief' -- plugins/
```

Older trigger phrases stay working; only output changes.

## Changing a scripted line

Scripted lines are verbatim — every workshop participant must see
identical words. Changing one is a product change:

- bump **both** manifests
- add a `CHANGELOG.md` entry saying what the old and new wording were
- say whether existing customers are affected; they keep the old
  wording until they update

## Changing a contact address

It appears in scripted lines, in the feedback template's `To:` line,
in `.claude-plugin/marketplace.json`, and in `README.md`. Check all
four:

```bash
git grep -n 'officeofone.ai'
```

## Anything visual

Email HTML has rules a browser does not: inline styles only, no web
fonts, no flex or grid, and it must survive Outlook's Word renderer
and dark-mode inversion. The brand style guide (Drive, `05-Brand/`) is
the source for palette and type.

## Anything at all in the plugin

- `plugins/office-of-one/.claude-plugin/plugin.json` — bump the version
- `.claude-plugin/marketplace.json` — bump it to the same number
- `CHANGELOG.md` — describe the change
- Tag the release once merged

## No personal data, ever

Templates ship as structure, not content. Examples inside skill files
use invented names — Sam, Mia, Dana, Alex — never real people, whether
teammates, their families, or customers. Before committing:

```bash
git grep -niE '@(gmail|outlook|yahoo)\.com|\b[0-9]{3}-[0-9]{3}-[0-9]{4}\b'
```

## Changing a design decision

Design decisions live in Drive, `01-Product/Design-Decisions/
DECISIONS.md`, and it is append-only. Add a new entry saying what it
reverses and why; never edit the old one.
