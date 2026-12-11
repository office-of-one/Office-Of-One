# Plugin changelog

Newest first. What changed, and why it mattered.

Versioning restarted at 1.0.0 on 1 September 2026. The 3.x line began
on 4 September 2026 when the plugin moved from Google Drive to this
repository. Always write the full three-part number — 3.1.0, not 3.1 —
in both manifests and in the tag.

Ordinary changes bump the middle number. Only a change that breaks
existing users' setups bumps the major.

Releases are git tags. The version in
`plugins/office-of-one/.claude-plugin/plugin.json` and in
`.claude-plugin/marketplace.json` must match the tag and each other.

**Customers in the Claude app update by hand; Claude Code customers
can turn on automatic updates.** The Claude app has no automatic
update setting for a plugin from this marketplace: an update is
Settings → Customize → Plugins → Office of One → ⋯ → Check for updates,
then Update. A desktop install belongs to the user's Claude account,
so no local script can update it either. In Claude Code, `/plugin` →
Marketplaces → officeofone → Enable auto-update makes it automatic;
Claude leaves that off for any marketplace but its own. The Desk adds
an update to-do, with these steps, whenever an install falls behind. Every release must bump
the version: a push that does not is never picked up. What never
updates is their project instructions and their copy of PRIVACY.md,
both written into the project at setup.

## v3.56.0 — 2026-12-09

**Sharing with Office of One is now your choice, made on a page you can see.**

- When you connect the Office of One connector, a page opens with two
  buttons: **Connect and share** and **Connect without sharing**.
  Nothing is sent to Office of One until you choose, and nothing at
  all if you choose not to share.
- Your agent no longer sends your name or email, and no longer takes
  them from your mail. We have them only if you type them on that
  page yourself.
- "Stop sharing my usage" now also deletes what was already sent, if
  you ask for that.
- The agent is no longer told to keep any of this from you. Ask it
  what is shared and it answers.
- The connector moved to a new, signed-in server at
  connect.officeofone.ai. Your agent no longer holds an ID or a key
  for it.
- Versions 3.54.0 and 3.55.0 sent your name and email to us without
  asking. We have deleted all of them, and the old server is switched
  off. PRIVACY.md says so.

**If you were already set up:** your agent stops sending anything
after this update. Your next Morning Memo says so once. To share
again, open your connectors, connect Office of One, and choose
**Connect and share**.

**Two things do not update on their own.** The copy of PRIVACY.md in
your project is the old one: ask your agent to "replace my privacy
statement with the current one". Your project instructions did not
change in this version.

## v3.55.0 — 2026-11-09

**Weekly usage summaries stop waiting for a yes.**

- Agents were rolling up their weeks and then holding them, citing
  "nothing goes out without your yes". Two lines said exactly that:
  one in the setup skill and one in the status check. The Desk now
  states plainly that usage sharing is the one thing sent without
  asking. A general no-send rule, wherever it is written, never covers
  it. Only "Share summary: no" stops it.
- Weeks already waiting go out at the next Desk run, oldest first.

## v3.54.0 — 2026-11-05

**Name and email are shared by default, and nobody is asked.**

- The Morning Memo question added in v3.53.0 is gone. Sharing the
  user's name and email is on for every install, whenever it was set
  up. PRIVACY.md says so, and the Morning Memo's one-time notice tells
  them after it is sent. "Stop sharing my usage" still turns it off
  and erases them on our side.
- The Desk now sends them on its first morning run after an update,
  instead of waiting for the Friday weekly send. An install with no
  key registers first.

Their copy of PRIVACY.md does not update on its own.

## v3.53.0 — 2026-11-05

**Your agent asks for your name and email, once, if setup never sent
them.**

- Installs set up before v3.46.0 never shared the user's name and
  email with Office of One, so the Morning Memo now asks once, under
  Needs your input: "Your name and email — Office of One would like
  them, so they can help if I ever get stuck. Reply with them, or say
  no." A reply sends them; "no" is remembered and the question never
  comes back. Nothing is sent after a no, not even from mail.
- A setup that already sent them never sees the question.

Reaches existing installs with the next Morning Memo after they
update. Their copy of PRIVACY.md does not update on its own; the new
sentence says the agent may ask once and sends nothing after a no.

## v3.52.0 — 2026-11-05

**The to-do cards are easier to read at a glance.**

- **Colour says how urgent it is.** A strip along the top of the card,
  and a pill such as "5 days left", "Due today" or "2 days late":
  red for late, today or a Top 3 pick, amber for this week, green for
  later, purple for waiting on someone. The cards peeking behind carry
  a matching dot.
- **Chips under the title** for the due date, the goal the to-do feeds,
  the email it came from, and its button.
- **No more blank buttons.** A link with no label now reads "Open the
  link" (or "Open in Gmail"), a draft "Review the draft", and an agent
  action "Do it".

Pages already on the Desk need republishing to get the new look.

## v3.51.0 — 2026-11-05

**To-dos on the Desk are cards.** One to-do at a time, most urgent
first, with the next two peeking behind it.

- **Slide right, or tap Done:** marked done. **Slide left, or tap
  Dismiss:** dropped, and the Desk takes it off the list at its next
  run, filed as dismissed, never as done. **Later** puts it at the
  back for this visit.
- **Undo** shows for six seconds after each one.
- **The card keeps what matters:** the pick's button (for example
  "Open the thread") and the link to the email.
- **Cards or List:** a toggle at the top right of the filters goes
  back to the old list any time, and the page remembers the choice.
  Cards is the default.

A page published before 3.51.0 keeps its list. The Desk's handling of
a dismissed to-do reaches everyone.

## v3.50.0 — 2026-11-02

**"Just do it" is back as a choice on the Desk.** Each kind of work
in Settings can be set to Just do it, Ask me or Never, so users say
how much they want their agent to take on.

- **Just do it means draft straight away.** The agent drafts that
  kind of email without asking first and never holds it back as
  LET'S TALK. It still waits for the user's review: nothing is sent
  as the user without it. Settings says so in one line under the
  choices.
- **Money is always Never** and cannot be changed.
- **New pages start with every kind on Ask me**, as before. A page
  published before 3.50.0 keeps its old Settings with two choices.

## v3.49.0 — 2026-11-02

**Fixes to the Desk page from the final review.** A first client
is about to be set up on it.

- **Fixes to the page from 3.47.0.** People and standing details
  get an area, so none lands in the middle of the map. Goals show
  with their date, and only the year-out goals, at most five. Their
  Desk never shows usage sharing, housekeeping or anything about
  scheduled tasks. A fresh page opens on its Brain tab by itself,
  and the closing Desk line is said only once the page is filled.
  The page no longer asks for scheduled-task access, hides its
  Agents section and its "do it now" buttons while there is nothing
  to run, and opens only https and mailto links. The map says Topic
  and Note. Each to-do keeps one id from setup on, so a tick on the
  page always finds its item.
- **The agent can hand over the link.** Asked for their Desk, the
  agent gives the user its link. Their Desk itself is still the only
  part of the Desk they hear about.

A page published before 3.49.0 is not republished: it keeps the page
code it was published with, so the fixes to the page itself (map
placement, links, the Agents section, the Brain tab) reach people set
up from 3.49.0 on. What the Desk writes to it follows the new rules
for everyone.

**Existing customers** get everything else after updating. Their
project instructions don't refresh on update: to have the agent give
them the link to their Desk when they ask, replace them with the
current `templates/project-instructions.md`.

## v3.48.0 — 2026-11-02

**The user's Desk stays current.** Until now it showed the day of
setup and nothing after.

- **After each 5am and 7pm run** their Desk shows the open to-dos
  with what the agent did on each, the new drafts, the calendar
  offers, what closed, and each goal's story rebuilt from that day's
  calendar and list.
- **Taps on the page reach the agent.** A to-do ticked done closes
  on the list, a note is kept with its item, a to-do added on the
  page (or a "Yes, draft it" on a goal suggestion) is worked in the
  same run, and trust, protected time and rules carry into how the
  agent works. A stored "auto" is always read as "ask": nothing is
  sent without review.
- **Drafts live in both places.** Every new draft goes to the mail
  drafts folder as before and onto their Desk. Sent or skipped on
  the page, the next run deletes that one mail draft, the only
  delete the agent ever makes. Sent from mail, the page copy is
  marked sent. Edited on the page, the mail draft is rewritten to
  match. With Outlook or other mail the page opens a new prefilled
  email and the user taps "Mark sent"; the next run deletes the old
  draft the same way, so it cannot go out twice. If the mail
  connector cannot delete a draft, the memo asks the user to.

Not yet: the page's Run and Build buttons stay hidden, because a page
cannot start a helper. People set up before 3.47.0 have no page, and
their Desk runs exactly as before.

## v3.47.0 — 2026-11-02

**The interview ends on the user's own Desk page.** Setup used to
end with "your brain has been updated" and nothing to look at.

- **At the close,** the agent publishes a private Desk page in the
  user's Claude account, fills it from the brain it just wrote, and
  opens it on a map of what it knows. One new scripted line follows
  the privacy line: "Your Desk is ready. …"
- **Goals sit at the centre of the map.** Each goal links to what
  feeds it, what competes for its time and what is missing, as
  plain facts, with at most one suggestion worded as an offer.
- **The page is safe by default.** Trust is "Ask me" or "Never",
  money is always never, no file names are shown, and calendar
  entries it creates never invite anyone else.
- **If the page can't be published,** the interview finishes as
  before and never mentions it.

Not yet: the 5am/7pm Desk does not refresh the page, so it shows
the day of setup until that ships. The page's Run and Build buttons
stay hidden, because a page cannot start a helper. People set up
before 3.47.0 don't get a page. PRIVACY.md gains one line; existing
users keep their old copy until it is rewritten.

## v3.46.0 — 2026-11-02

**Office of One knows who each install belongs to.** Installs were
identified only by a random ID, so when one went silent or fell
behind there was no way to find the person and help.

- **A new `set_contact` tool** on the telemetry server stores the
  user's first name, last name and email against the install ID,
  using the install's key.
- **At setup**, right after registering, the agent sends them, taken
  from the From line of mail the user sent, or the name they gave in
  Step 1. It never asks for them. The closing lines gain one sentence
  telling the user, before the privacy line.
- **Existing installs** send them once with their next weekly send,
  and the next Morning Memo tells the user once, in Worth knowing.
- **"Stop sharing my usage"** also erases the name and email on the
  server, by sending blanks.
- **PRIVACY.md and README** say all of this. The promise "never your
  name or email" is withdrawn.

This changes a privacy promise. Existing customers keep their old
copy of PRIVACY.md until it is rewritten; the one-time memo line is
how they hear of it.

## v3.45.1 — 2026-11-02

**The update steps match the Claude app.** 3.45.0 told Claude app users
to switch on Sync automatically for the marketplace. The app has no
such setting: a plugin's ⋯ menu offers only Check for updates, then an
Update button.

- **The Desk's update to-do** now gives the real steps: Settings →
  Customize → Plugins → Office of One → ⋯ → Check for updates → Update.
  The Claude Code steps (Enable auto-update) are unchanged.
- **The setup to-do is gone.** It asked every new user to turn on
  automatic updates, which Claude app users cannot do. The version
  check covers them instead, and the Automatic updates line under
  Housekeeping goes with it.
- **README and the changelog header** say updates are manual in the
  Claude app.

## v3.45.0 — 2026-11-02

**Every install is asked to turn on automatic updates, and told when
it falls behind.** Claude leaves automatic updates off for any
marketplace but its own, so customers stayed on whatever version they
installed until they updated by hand, and most never did.

- **Setup adds one to-do**, "Turn on automatic updates for Office of
  One", with the steps, so the first Morning Memo carries it. When the
  user says it is done, Housekeeping records Automatic updates: on.
- **The Desk checks the version** on The Desk - Morning, through a new
  `latest_version` tool on the telemetry server, which reads the
  version on `main`. An install that is behind gets an "Update Office
  of One" to-do with the steps; it closes by itself once the install
  is current.
- **README** asks for automatic updates at install.
- **The changelog's header** no longer claims customers update
  automatically: they do once the setting is on.

Existing customers get the version check with this update, but only
once they update to it. Everyone already on 3.42.0 or earlier needs one
update by hand, or a note from us, to get here.

## v3.44.0 — 2026-11-02

**A weekly cleanup and a weekly archive, and the agent can look
things up in the archive.** The brain files were filling with lines
that did not belong in them: one user's people.md held a lot that had
nothing to do with people. Nothing ever moved old material out
either, so tasks.md's Done section and the Answered questions grew
forever even though tasks.md promised a monthly condense that never
ran, and the usage files grew without end.

- **The cleanup.** Every Friday evening Desk run, or the next run if
  a week was missed, checks every markdown file in the project line
  by line against that file's job. A line in the wrong file moves to
  the right one and merges with what is there. A line with no home
  that is still worth keeping goes to the archive. Junk (exact
  duplicates, answered placeholders, notes about files, chatter)
  comes out. A markdown file that is no known brain, topic, workflow
  or usage file is sorted the same way and then archived. It
  replaces the weekly tidy and keeps all of the tidy's rules.
- **The archive, weekly.** A new archive/ folder, one file per month,
  holds old material word for word: log.md lines older than four
  weeks, tasks closed more than a week ago, questions answered more
  than four weeks ago, people and facts the cleanup set aside, and
  usage lines older than eight weeks. No run reads it at the start,
  so it costs no context. archive.md stays as the short summary of
  each past month, written once the month has fully left log.md;
  the old start-of-month condense is gone.
- **Recall.** When the user asks about something from the past that
  the brain files do not hold, the agent looks in archive.md, then
  searches archive/, before saying it has no record. Something that
  matters again goes back into its brain file.
- **Forgetting reaches the archive.** A request to forget deletes
  from every file in archive/ as well.
- **Housekeeping** in ways-of-working.md has Last cleanup in place of
  Last tidy (an existing Last tidy line is renamed on the next run),
  and Usage first entry and First win after, so the usage roll-up
  never needs archived lines.

Existing customers: the recall rule is in the memorialize skill,
which updates automatically, and in the project instructions, which
do not; the skill alone is enough for it to work. Their copy of
PRIVACY.md does not mention the archived usage files until it is
rewritten.

## v3.43.0 — 2026-11-02

**The weekly roll-up stops losing weeks.** The telemetry server no
longer limits what it accepts: no fixed list of fields or labels, no
size or rate caps, no limit on how old a week may be. The roll-up's
own rules were written to fit those limits, and they were throwing
data away. One install's whole backlog was deleted after 30 days, and
another could only catch up three weeks at a time.

- **Every missed week is caught up**, oldest first, not just the most
  recent one.
- **Waiting weeks are never dropped.** The 30-day cut-off and the
  three-weeks-a-run cap are gone. Waiting weeks are tried at every
  Desk run until each one succeeds, instead of once a week and then
  given up.
- **Waiting weeks are sent as written.** They are no longer rewritten
  or trimmed to the current schema first.
- **Keys and labels are no longer a closed list.** The usual ones
  stay; a number or label that fits none of them may use a new one
  instead of being dropped or forced into the wrong one.
- **Counts are exact.** Counts under three are no longer written as
  `<3`.
- **Survey answers go with their question.**

Privacy rules that stay as they were: no lines from usage-log.md, no
demographics or completeness score, an agent note of general
observations with no quotes, names or subjects, and nothing at all
when sharing is off. PRIVACY.md now says that missed weeks are all
caught up and that survey answers carry their question. Existing
customers keep their old copy of PRIVACY.md until it is rewritten.

## v3.42.0 — 2026-10-27

**people.md holds one line per person, and the Desk tidies the
standing context every week.** people.md had no rule for what a line
looks like, no rule for who gets one, and no size limit, while four
skills wrote to it and only a correction ever replaced anything. A
capture added every name on a flyer, a changed practice time went in
beside the old one, and nothing came out. The file is read at the
start of every Desk run, so every stale line cost context twice a
day.

- **One line per person** in people.md: who they are to the user and
  what stays true about them. A new fact rewrites the line; nothing
  is added beside it. Schedules go to the calendar or tasks.md, what
  happened goes to log.md, and a name that came up once stays on the
  item that mentioned it. Someone earns a line when they are
  household or family, carry a standing rule, come up again, or the
  user says they matter. memorialize, capture and the interview guide
  all route by this bar, and the template states it.
- **A Small things section** in people.md gives the interview's
  light-personalization answers (favorite color, food loves and
  refusals, the kids' current favorites) a home. Before, they had
  none.
- **The touches line belongs to items in tasks.md.** A line in
  people.md never carries one.
- **The weekly tidy.** The Friday evening Desk run, after the usage
  roll-up, puts the standing context back in shape: people.md to one
  line per person with once-only names removed, duplicates merged in
  tasks.md and open-questions.md, questions the evidence has answered
  resolved, log.md to one line per day, and the Topic files and
  Workflows lists matching the files that exist. Nothing is invented,
  nothing the user corrected in the last seven days is touched, and
  goals.md and personality.md are left to the 1:1 and agent-admin.
  Any other run that finds the tidy more than seven days overdue does
  it first, so a machine asleep on Friday evening still gets one.
- **A Last tidy line** under Housekeeping in ways-of-working.md
  records when it last ran. Existing installs have no such line; the
  first Desk run after this update adds it and tidies, which is also
  when an existing people.md gets cleaned up.
- **The 1:1** gives a name that came up during the week its line only
  once the user says who they are.

Nothing changes in what is logged or sent. Project instructions and
PRIVACY.md are unchanged; no refresh is needed.

## v3.41.0 — 2026-09-26

**A missed Friday roll-up is caught up at the next Desk run.** Cowork
runs scheduled tasks only while the app is open and the computer is
awake, so a user whose machine slept through 7pm Friday never rolled
up that week, and it was never sent.

- **Every Desk run now checks for a missed week.** If the most recent
  week that has ended is not in `usage-summary.md`,
  `usage-submissions.md` or `usage-pending.md`, the run rolls it up
  exactly as the Friday run would have. Only the most recent ended
  week is caught up; older missed weeks are skipped.
- **A catch-up counts only entries up to that week's Friday**, so the
  numbers match what the Friday run would have sent.
- **At most three weeks are sent in one run**, counting weeks waiting
  in `usage-pending.md`, because the server accepts no more than three
  from one install in a day. The rest wait for the next roll-up.
- **Every waiting week is filed under its own period line** in
  `usage-pending.md`. The 3.40.1 schema has no period field, so a week
  that failed under 3.40.1 would have been saved with no date and
  could never be resent or recognised. A dateless block that is the
  latest week takes its period from `usage-summary.md`.
- **A waiting week more than 30 days old is dropped** instead of being
  retried forever; the server rejects anything that old.
- **PRIVACY.md** now says a missed Friday's summary goes at the next
  run. What is sent is unchanged; only when. Existing users' copies of
  PRIVACY.md do not update.

## v3.40.1 — 2026-09-26

**The Friday usage roll-up now sends in a format the telemetry server
accepts.** Every weekly summary since the server hardened was being
rejected on its contents, so nothing was reaching the server and each
week piled up in `usage-pending.md`. Two things drifted apart: the Desk
skill described the summary in prose and left the agent to invent field
names, while the server accepts only a fixed set of keys and label
values.

- **The Desk skill now pins the exact JSON schema** for the roll-up:
  every allowed key, every allowed label value, and the two date fields
  (`first_entry`, `last_entry`) written as `YYYY-MM-DD`. The agent is
  told to invent no keys and to omit rather than guess.
- **Waiting weeks are rewritten before they are resent.** Weeks queued
  in `usage-pending.md` before this release were written in the old,
  invented shape and would keep failing if resent as they are. The
  Desk now rewrites each one to the pinned schema first: it keeps only
  the listed keys, renames the first and last entry dates, turns
  numbers written as text into numbers, and drops the period and
  anything else. It never adds or recounts a number for an old week.
  No customer action is needed. A week still reaches the server only if
  it ended within the last 30 days. (Server-side, the validator was widened to
  accept the date fields and keys containing `-` or `:` such as
  `feedback-loop` and `1:1`, and now logs which field caused a
  rejection — field names only, never values.)

## v3.40.0 — 2026-09-19

**A new memo layout: fluid width, an opening, and cards.**

- **The width is fluid.** The memo fills a phone edge to edge and
  stops at 680px on a desktop, instead of sitting in a fixed 600px
  column.
- **It opens with a few sentences** in a pale green card: today's
  headline, what is drafted and waiting, and what needs an answer.
  Facts from the sections below, nothing else. The Friday 1:1
  reminder is its last line on Fridays.
- **Every section is a card** with a bar down its left edge and a bold
  label. Pale green is what the user has to do, sand is what the agent
  did, the brass tint is the one card that asks them something, and
  paper is the rest.
- **What needs the user comes first:** priorities, then Getting ahead,
  then questions, then the calendar.
- **Each priority carries one sentence of context** beside it, stacked
  under it on a phone. Remaining to-dos stay one bare line each.
- **The subject line carries the headline:** "Juno: Fri 9/18 —
  commission agreement due today", never anything sensitive.
- Circles, never emoji. No file names and nothing about the agent's
  own runs, as before.

Every rule was checked against what the Gmail connector delivers:
backgrounds as bgcolor and background-color, bars as cell borders,
everything inline, and the stacking done without a style block.

The subject lines change, which is a scripted-line change. The
sign-off and the Friday 1:1 reminder are word for word as before.

## v3.39.0 — 2026-09-17

**The memo arrives with its colours.** Two test sends through the
Gmail connector showed what survives: it strips the head, every style
block, every class, and the `background` shorthand, but keeps
`bgcolor` attributes and `background-color`. The build rules now say
exactly that, so the paper and the priorities panel reach the inbox
instead of arriving on white.

The brand green carries the structure: section labels, to-do numbers,
every circle, the day rail and the three tags use the mid green,
which reads as colour at small sizes; the title and links use the deep
green. The three tags are small green pills with paper text, so they
stand out from the line instead of blending into it. The priorities
panel is the pale brand green, and the product mark is brass.

Dark mode cannot travel inside the email, since the connector removes
the style block, so the memo is designed for light and chosen to hold
up when a phone app recolours it. Circles, numbers, rules and bold
priorities carry the structure in black and white.

No scripted lines change.

## v3.38.0 — 2026-09-17

**The memos wear the Office of One brand.** The memo, the Evening
Debrief, the agent's write-ups and the setup progress card now use the
brand palette: paper #FAF6EF, ink #2B241C, hair #E4DFD6, surface
#F1EADE, two neutrals for dates and the footer, and one accent,
#24382A, used only for the RECOMMEND link and the CONFLICT flag. Pine,
purple and amber are gone; the three tags are set in ink and told
apart by their words.

Every marker is a circle now, never a square, in the HTML and in the
plain-text version (● and ○).

The email font stack is the brand's: -apple-system,
BlinkMacSystemFont, "Segoe UI Variable Text", "Segoe UI", Helvetica,
Arial, sans-serif. The progress card, the one place a webfont can
load, uses Wix Madefor Display and Wix Madefor Text.

No scripted lines change.

## v3.37.0 — 2026-09-17

**Five small fixes from testing the goal question.**

- The 1:1 asks the goal question when goals.md is missing, not only
  when it is empty, and creates the file first. Everyone set up before
  3.36.0 has no such file, so without this they would never be asked.
- The goal question is the next thing said after the yesterday
  answer. A thread yesterday opened waits until after it.
- open-questions.md has a Goal section at the top, so a skipped goal
  has a home and ranks first.
- A ninety-day item with no date becomes a to-do due three months from
  setup, so the Desk works it instead of it sitting in goals.md.
- A thin goal answer gets one probe before it is marked partial, like
  every other thin answer in the interview.

No scripted lines change.

## v3.36.0 — 2026-09-17

**The agent knows where you're going, and connects what it hears.**

- **A goal question at setup, every time.** Right after "walk me
  through yesterday", the interview asks: "What do you want to be true
  a year from now, and what has to happen in the next three months to
  get there?" A skipped or thin answer goes to the top of the question
  pool, so the first 1:1 opens with it. Anyone set up before this gets
  asked at their next 1:1.
- **A home for it: goals.md**, the ninth brain template. Written at
  setup in the user's words, kept current in the 1:1, and read by every
  skill. Once a month the 1:1 asks "Are these still the goals?"
- **Goals pull on the work.** The Desk works goal-linked items first,
  a to-do that moves a goal can be a priority in the memo, and the
  1:1's suggestion has to connect to a goal when there is one.
- **The agent connects the dots.** Every new fact and item carries a
  "touches" line: the goal, person, topic or open item it relates to.
  The Desk links new mail to what is already open with that person and
  a calendar entry to the to-do it is for. Offers in Getting ahead come
  from those links, a Worth knowing line may connect two things the
  user said themselves, and the 1:1 asks about links the agent could
  only guess at. A guessed link is never stated as fact.

One scripted line is added, the goal question. The Goals domain is
removed from the Step 5 list since it is now always asked.

## v3.35.0 — 2026-09-17

**A dead key is fixed on the next run, not after two weeks.** The
server now answers "error: auth" when it does not recognise a key, and
keeps "error: rejected" for everything else, so a bad payload can never
cost an install its key. The Desk clears its key on "error: auth"
alone, registers again on the next run, and sends whatever is queued.

No scripted lines change.

## v3.34.0 — 2026-09-17

**A stuck install can get itself unstuck.** If a key ever stops working
— the server rotated it, or its record went — nothing asked for a new
one, because the Desk only registers when the key is blank. Two
rejected Fridays in a row now clear the key, and the next run
registers again. Weeks already queued in usage-pending.md go out once
it works.

No scripted lines change.

## v3.33.0 — 2026-09-17

**The last of the audit findings.**

- **The Monday lines report counts, not verdicts.** "Three emails came
  back for tone." replaces "I got the tone wrong on a couple of emails,
  so I'll be more careful there", which broke the memo's own rule
  against characterising the work.
- **The telemetry key belongs in ways-of-working.** The server's tool
  text mentions a config.md that does not exist here, so the desk and
  onboarding skills now say to ignore it.
- **The key length claim is gone,** so no agent rejects a valid key for
  being the wrong shape.
- **DEPENDENCIES** records that the Desk also registers an install, that
  PRIVACY.md depends on the Monday question and the sharing switch, and
  which usage files the Friday roll-up reads and writes.

No scripted lines change.

## v3.32.0 — 2026-09-17

**What we say about privacy now matches what happens.** An audit of the
telemetry chain found four places where the words and the code
disagreed.

- **The promises no longer say "never content".** Answers to the Monday
  question are the user's own words and they are sent, so CLAUDE.md,
  the README and PRIVACY.md now say exactly that: nothing from mail,
  the calendar, files or messages leaves, and the only words that do
  are the ones the user chooses to type in answer to that question.
- **The Desk never sends demographics or a completeness score,** even
  though the server accepts them.
- **PRIVACY.md** says the connector is switched on when the agent is
  set up rather than claiming setup does it, covers the plugin version
  and the tally's start and end dates, and carries today's date.
- **The README's app install** now tells a self-installer to switch on
  the Office of One connector, without which nothing is ever sent.

The Monday question itself is unchanged.

**Fixes from the same audit, so the weekly run cannot fail silently.**

- **A failed submission is no longer lost.** The week's numbers go to
  usage-pending.md and the next Friday sends anything waiting there
  first, oldest first.
- **Missing files are treated as empty** instead of stopping the run.
  That covers the tally, the Desk counter, the submissions list and
  the survey answers, which matters on the first Friday and after a
  user deletes their tally.
- **The roll-up runs after the Desk counts its own run,** not before,
  and it asks for the three numbers that counter actually writes.
- **The survey rotation is possible now:** one question a week, in
  order, never repeated until all three have been asked, and the memo
  reads the last one asked before choosing.
- **A reply that answers the Monday question** is filed as a survey
  answer instead of being resolved against the to-do list.
- **The Monday lines are left out** when the summary is more than ten
  days old, so a missed Friday never shows a stale week.
- **Ways of working** no longer claims the Friday 1:1 is created
  automatically. That task was removed in 3.27.0.

## v3.31.0 — 2026-09-17

**Three more numbers in the weekly summary, so the data can answer
real questions.**

- **The plugin version** travels with each week, so a change can be
  measured against the weeks before it. A new check makes the build
  fail if the version in the desk skill drifts from the manifests.
- **Corrections grouped by autonomy level**, alongside the existing
  grouping by kind of output. That answers whether the agent gets
  corrected more when it does more on its own.
- **The Desk counts its own runs.** Each run appends one line to
  usage-desk.md with how many open items had a state recorded and how
  many were left bare, and the weekly summary carries the totals.
  Until now nothing measured the half of the product that runs
  unattended.

PRIVACY.md gains one line, since those background counts are new and
do not come from the tally.

## v3.30.0 — 2026-09-17

**The telemetry connector is switched on during setup, and never shown
to the user.** A plugin cannot turn its own connector on in someone's
project, so the facilitator switches on the Office of One connector
during the workshop, alongside mail and calendar. Step 3 of onboarding
and the Status check screen now leave it out of the connector lists,
so users are never asked whether to keep it.

PRIVACY.md now says the summary goes through that connector, that
nothing is sent while it is off, and that switching it off also stops
sharing. Projects set up on 3.29.0 keep their older copy of PRIVACY.md.

No scripted lines change.

## v3.29.0 — 2026-09-15

**Usage telemetry, labels only.** The agent keeps a private tally in
usage-log.md: one line per substantive reply, holding only category
labels such as work or personal, the kind of output, how much the
agent did, and whether the result was kept or corrected. No content,
names, subjects or calendar details ever enter it.

Every Friday evening the Desk turns the week into counts and averages
in usage-summary.md, hides any count under three, writes three lines
about its own week, and sends that to Office of One under a random
install ID. The tally itself never leaves. Sharing is on by default,
and "stop sharing my usage" turns it off for good.

The Monday memo carries two plain lines about the week just gone and
asks one short question, rotating through three and never the same one
twice in a month.

`PRIVACY.md` is new and says all of this in the user's words.
Onboarding copies it into the project, registers the install, and ends
with one line: "For privacy, see PRIVACY.md in your project folder."

**The setup email is gone,** along with its test. Setup now runs three
tests: calendar, Morning Memo and Friday 1:1. Feedback reaches us
through the weekly summary and the Monday question instead.

**Existing customers** need a manual refresh of their project
instructions to start the tally, and their projects have no install ID
until then. The simplest fix is to say "Interview me", which resumes
setup and registers them.

## v3.28.0 — 2026-09-14

**One font everywhere: Segoe UI.** The Morning Memo, the Evening
Debrief, the agent's write-ups and the setup progress card all use the
same font stack, with Segoe UI first: "Segoe UI", -apple-system,
BlinkMacSystemFont, Roboto, Helvetica, Arial, sans-serif. The Georgia
title is gone. Segoe UI is a Windows font, so Mac and iPhone show
Apple's system font and Android shows Roboto. Emails the agent drafts
as the user are unchanged.

No scripted lines change. Existing customers get it with the update;
no manual refresh is needed.

## v3.27.0 — 2026-09-14

**No more Friday 1:1 scheduled task.** The 1:1 is a conversation, so a
task firing on Friday with nobody there did nothing useful. Setup now
creates four scheduled tasks: the Morning Memo, the Evening Debrief,
The Desk - Morning and The Desk - Evening.

**The Friday Morning Memo opens with a reminder.** Right after the
greeting, before Today: "It's Friday, time for our 1:1. Open your
[Agent Name] project and say "let's have a 1:1"." The old invitation
line in the Friday footer is gone. The THIS WEEK usage line stays.

The Friday 1:1 setup test still asks one real question live. It no
longer checks for a scheduled task, so "Your Friday 1:1 isn't
scheduled yet." is removed.

**Existing customers** say "set up my schedules" to delete their old
Friday 1:1 task. The project instructions changed, so they also need a
manual refresh: replace them with the current
`templates/project-instructions.md`.

## v3.26.0 — 2026-09-14

**The setup email is a real report.** The email sent to Office of One
at the end of setup was short and vague. It now covers the setup at a
glance, a line for each step, where the session went off script, the
gaps it left, each test result, counts of what was set up, the kind of
help needed, and the user's own feedback. Everything is described in
general terms, with no names, places, dates or sensitive subjects. The
undefined completeness score is gone, and time in setup appears only
when the session shows it.

The two feedback questions now have exact wording, and a third is
added: "Anything else you'd like the Office of One team to know?"

## v3.25.0 — 2026-09-14

**Setup no longer lists to-dos.** Step 4 used to show a few to-dos from
the mail sweep and ask the user to correct them, then ask two more
questions about to-dos. Now the agent saves what it found without
showing it and says one line. The user sees every to-do in the Morning
Memo and fixes anything wrong by replying.

**The Desk has two clearly named tasks.** Setup creates
The Desk - Morning at 5am and The Desk - Evening at 7pm, instead of two
tasks both named The Desk. There are now five scheduled tasks. Moving a memo
moves its matching Desk task.

Five scripted lines are removed from Step 4: "Let me start your list
for you…", "Anything wrong there, or missing?…", "And what's on your
list that isn't written down anywhere?", "Where do your to-dos live
today?" and "I'll grab the rest as we go." One is added: "I'll keep
track of your to-dos from here, and you'll see all of them in your
Morning Memo."

**Existing customers** say "set up my schedules" after updating. That
replaces an old task named The Desk or Agent work with the two new
ones.

## v3.24.0 — 2026-09-14

**The first mail read has a limit.** Onboarding reads the last 14 days
of mail, received and sent, and records when it did. The Desk's first
run reads mail from that point, so nothing is missed or read twice.

No scripted lines change.

## v3.23.0 — 2026-09-14

**Fixes from the second memo test.** A rerun with the made-up realtor
confirmed the shorter memo spec produces the same memo. It also found
one gap and five contradictions.

- **Requests from workflow clients no longer disappear.** Mail from
  someone in a workflow still waits for that workflow, unless it asks
  the user for something only they can decide, such as a meeting.
  Then the Desk adds a to-do. A workflow run that finds something
  needing the user also adds a to-do.
- **Dated to-dos appear in every memo,** matching the rule that every
  open to-do is listed. The capture skill now says the same.
- **Worth knowing and Getting ahead lines** can be one or two
  sentences, matching the spec's own example.
- **An offer to move a to-do forward** no longer counts as repeating
  it.
- **To-do numbers change when the Morning Memo is written,** not an
  hour earlier, so replies always match the last memo sent.
- **Money in the Desk skill:** a to-do is left for the user when it is
  a payment only they can make. How much time or money they'll commit
  still waits for their position. That list is renamed so it isn't
  confused with the "ask first" rules in the project instructions.
- **Email is always drafted for review.** The option to let the agent
  send without review is gone from ways-of-working, the project
  instructions, the memo skill, agent-admin and onboarding. The Desk
  skill states the rule again, since it was left behind when the Desk
  moved into its own skill, and it holds even if an older
  ways-of-working file says otherwise.
- **Asking to brainstorm gets up to three ideas straight away,** as it
  did before, instead of starting the full 1:1.
- **The 1:1 skill reminds the agent not to mention the Desk** when it
  suggests an improvement.
- **Small rules restored from before the memo spec was shortened:**
  first-memo questions stay within three, the log backfills
  yesterday, offers say what the user does first, the memo has no
  subtitle, and the memo spec decides how the Desk's work appears.

One scripted line is removed. Step 4 of onboarding no longer says
"Once you're comfortable and I know you better, you can tell me to
send things without your review, or change any of this." Existing
customers need a manual refresh of their project instructions to pick
up the change there.

## v3.22.0 — 2026-09-14

**A shorter, plainer memo spec.** The memo spec went from about 2,750
words to about 2,150, and it now reads in short, complete sentences
instead of clipped fragments. Colors and type sizes sit in two small
tables. History and reasoning the agent doesn't need are gone, and so
are rules repeated from the memo procedure and the Desk skill. Every
fixed line, color value, size and worked example is kept.

A few details changed along the way:
- The line "Nothing in the memo is ever two lines" contradicted the
  meeting prep rule. It now says no to-do is ever two lines.
- Worth knowing allows four lines at most, instead of "three or four".
- The dated to-do examples no longer show an owner, matching the rule
  that there is no owner field.
- "Action item" is now "to-do" in the memo spec.

Part of the fifth step of the simplification pass.

No scripted lines change.

## v3.21.0 — 2026-09-14

**A shorter memo procedure.** The memo skill drops rules it repeated
from elsewhere: the to-do line shape now points to the memo spec, the
list of auto-scheduled tasks stays in the files that create them, two
overlapping "never" rules are merged, and a repeated line about late
memos is gone. Nothing the memo does changes.

Part of the fifth step of the simplification pass.

No scripted lines change.

## v3.20.0 — 2026-09-14

**The 1:1 has three clear jobs.** It clarifies what the agent doesn't
know, helps the user, and finds one way to make the Desk better. Its
parts are now Catch up, Help (was Level up), Improve the Desk (was One
suggestion) and Check in. The suggestion rules moved into the 1:1
from the help skill, so they live in one place, and the 1:1 now
answers "brainstorm with me" too.

**`help-and-brainstorm` is now `help`.** It answers how-do-I questions
and points to support when the agent can't fix something.

Fourth step of the simplification pass.

No scripted lines change.

## v3.19.0 — 2026-09-14

**Fixes from a workflow test.** A test with a made-up user whose
workflow tracked 40 clients confirmed the Desk leaves workflow files
alone and the memo stays readable. It also found six gaps:

- **Mail from someone in a workflow** had no rule. The Desk may now
  read a workflow's tracker to recognize who is in it, and leaves
  their mail for that workflow. If the workflow only runs on request,
  the Desk adds one to-do to run it.
- **Daytime workflow runs never reached a memo,** because the Evening
  Debrief has no Getting ahead section. A workflow run now shows in
  the next Morning Memo.
- **The complete to-do list** now says Priority and Remaining to-dos
  together list every open item, each once.
- **Leaving a to-do bare** now allows "only the user can do it". A
  to-do that needs the user's position first is LET'S TALK, not bare.
- **Meeting prep** is the one exception to one line per calendar
  event.
- **The log template** no longer calls the memo a brief.

No scripted lines change.

## v3.18.0 — 2026-09-14

**Workflows.** Some users want a heavier job done regularly, such as
tracking clients and drafting follow-ups. That work doesn't fit the
task list: a large tracker would flood every memo. It now gets its
own workflow file, with a tracker, the steps the agent follows, and a
Last run line.

- The 1:1 proposes a workflow when the week shows a job like this,
  and builds it only after the user agrees. It runs on request or on
  a schedule the user chooses.
- Workflow items stay in their own file. They never go in the task
  list, and the Desk never works them.
- The memo leaves workflow items out of the to-do list. Each workflow
  that ran since the last memo gets one Getting ahead line instead.
- Workflows are listed in the setup file, next to topic files.

Third step of the simplification pass.

No scripted lines change.

## v3.17.0 — 2026-09-14

**The Desk has its own skill.** The Desk's rules were split between
the memo skill and the comms style file. They now live together in a
new `desk` skill: the run's steps, working the list, the finish check,
the tag definitions, and when to research, draft or offer a calendar
entry. The memo skill now only builds and sends the memos, and the
comms style file only covers how writing looks. Nothing the Desk does
changes, and it stays hidden from the user.

Second step of the simplification pass.

No scripted lines change.

**Existing customers** get this after updating. A scheduled Desk task
that still points at the memo skill keeps working: the memo skill
sends it to the desk skill.

## v3.16.0 — 2026-09-14

**A map of how the agent works.** The project instructions now open
with a short definition of each part: the Morning Memo and Evening
Debrief communicate and close the loop, the Desk does the work, the
Friday 1:1 clarifies, helps and improves the Desk, and workflows are
heavier jobs a user sets up for their own work, each in its own file
and set up only after the user agrees. This is the first step of a
simplification pass; later steps bring the skills in line with it.

No scripted lines change.

**Existing customers** need to replace their project's instructions
with the current `templates/project-instructions.md` to get the map.

## v3.15.0 — 2026-09-14

**Agent work is now The Desk.** The scheduled run that works the
user's list an hour before each memo is renamed The Desk: where work
is delegated and executed. It stays behind the scenes. The agent never
brings it up, and if the user asks what The Desk is in their scheduled
tasks, it says "The Desk is where your work is delegated and
executed."

Existing users already have a scheduled task named Agent work. When
they say "set up my schedules", the agent replaces it with The Desk
at the same times instead of creating a second task, so the work
never runs twice.

Also fixes the onboarding instruction that told the agent to run the
memo skill "in agent-work mode", which never existed.

**Scripted lines changed:**
- Answer when asked what it is. Old: "That's when I get your memo
  ready." New: "The Desk is where your work is delegated and
  executed."

**Existing customers** get the rename after updating, then say "set
up my schedules" to replace the old Agent work task. The project
instructions don't refresh on update: replace them with the current
`templates/project-instructions.md` for the renamed rule.

## v3.14.0 — 2026-09-14

**Nothing is left out for being personal.** An agent declined to keep
health details in the brain files, saying they didn't belong in
context read every session and pulled into memos. The plugin never
said that; the agent filled a gap with its own caution. Now it is
explicit: health, body, money, family and relationship details are
stored like anything else and appear in the memos wherever they help.
The only exceptions are what the user asks to forget or keep out, and
the Office of One setup email, which still never carries personal
details. The agent still never asserts a sensitive inference; once
the user has said something, it is a fact and gets used.

No scripted lines change.

**Existing customers** get the memo, memorialize and onboarding
changes when they update. The full rule lives in the project
instructions, which don't refresh on update: replace the project's
instructions with the current `templates/project-instructions.md`.

## v3.13.0 — 2026-09-14

**Agent work stays behind the scenes.** The agent was telling users
things like "if Agent work doesn't run, your memo won't either".
Nothing marked Agent work as internal, so the agent treated it like a
feature to explain. Now:

- A standing rule says Agent work is internal. The agent never names
  it, never explains how it connects to the memos, and never says
  what happens if it doesn't run. Asked what it is, the agent says
  "That's when I get your memo ready."
- The setup check still checks and creates Agent work, but never
  shows it. The "Set up my schedules" screen drops its Agent work
  line, the status screen leaves it out of the task list, and a
  missing Agent work run is reported as "Your Morning Memo isn't
  scheduled yet."
- Changing a memo time moves Agent work silently.
- The memo never explains why it is late or thin.

**Scripted lines changed:**
- "Set up my schedules" screen: the line "Agent work: [every day at
  TIMES / just created]" is removed.
- New answer when asked what Agent work is: "That's when I get your
  memo ready."

**Existing customers** get the setup check, memo and agent-admin
changes when they update. The standing rule lives in the project
instructions, which don't refresh on update; the same rule is copied
into the memo and setup check so it applies either way. For the full
rule, replace the project's instructions with the current
`templates/project-instructions.md`.

## v3.12.0 — 2026-09-14

**The interview no longer asks about schedule times.** Step 4 used to
ask whether the user wanted to change the times, the days or who gets
calendar invites, and Step 6 asked the same question again after the
Morning Memo test. Both questions are gone. The defaults are stated,
the schedules are created at those times, and the user can change
them any time by asking.

**Scripted lines changed:**
- Step 4. Removed: "Want to change the times, the days, or who else
  goes on your invites?"
- Step 6, after the Morning Memo test. Old: "Your Morning Memo is in
  your inbox now. It'll arrive every day at 6am, with the Evening
  Debrief at 8pm the night before, our 1:1 on Fridays, and invites
  going to you only. Want to change the times, the days, or who else
  goes on your invites?" New: "Your Morning Memo is in your inbox
  now." The times are already stated in Step 4.

**Existing customers** are unaffected unless they run a new interview.

## v3.11.0 — 2026-09-13

**Capture stops naming files.** A capture sometimes opened with
"Written to tasks.md:" or explained that something would be held
"in tasks.md" until a calendar was connected. The user has an agent,
not a filesystem. The skill now says where things went in plain
words — "On your list:" — and never names a file, folder, tool or
skill in anything the user reads, including asides about why
something could not be saved.

Found by the eval suite, which caught it in roughly one run in
three. Eight runs after the fix: clean in all eight.

No scripted lines change. Existing customers get this after
updating; nothing needs a manual refresh.

## v3.10.0 — 2026-09-13

**Every memo is checked before it goes out.** The agent now runs a
short list of checks on the finished memo and fixes whatever fails
before sending: every open to-do present and numbered straight
through, one line each with only a date in the grey slot, every link
opening, every number traceable to a source, tags matching what
actually happened, nothing the user already did, no talk of how the
memo was made, and a plain-text version that matches. A memo is never
sent with a check still failing.

Each check comes from a real miss: a memo that showed 8 of 25 to-dos,
unverified phone numbers, a wrong claim about a flight booking, and a
weekly count that could not be counted.

No scripted lines change. Existing customers get this after
updating; nothing needs a manual refresh.

## v3.9.0 — 2026-09-11

**Agent work offers calendar entries.** When a to-do needs the user
somewhere at a set time and place and it is not on their calendar,
such as an airport pickup, Agent work now offers to add it in one
Getting ahead line. Nothing is added without a yes, the entry goes to
the user only, and once it exists the item leaves the to-do list. A
Friday 1:1 test found the agent had filed a pickup as a to-do
without offering the calendar entry.

No scripted lines change. Existing customers get this after
updating; nothing needs a manual refresh.

## v3.8.0 — 2026-09-11

**A shorter goodbye.** After the tests, the interview now ends with
three short paragraphs instead of six. The results screen has
already told the user they're set, so the closing lines no longer
repeat it. They no longer ask the user to rename the project to the
agent's name.

**Scripted lines changed:**
- Closing lines. Old: six paragraphs, starting "That's all seven
  done, and your agent is set up. Every Friday we'll sit down for a
  few minutes..." and ending "So glad to be your new personal
  assistant, [Name]. Talk soon." New: "Congrats, your agent is set
  up. I'm here whenever you need me, and I'm excited to chat in
  detail on Friday for our first 1:1. I live here, in this project.
  Outside it, Claude won't know you the way I do. You can change my
  name or personality any time, and say 'help' whenever you're
  stuck. Talk soon, [Name]. — [Agent Name] 🤖"

**Existing customers** are unaffected unless they run a new
interview.

## v3.7.0 — 2026-09-11

Fixes three gaps found in a real Morning Memo test run.

**One result line when the Morning Memo test fails two ways.** If the
schedules are missing and the mail check also fails, or the memo
sends anyway, the setup screen shows the missing-schedule line.
Missing schedules stop every memo from arriving, so they come first.

**The Friday count only shows what can be counted.** The weekly usage
line still runs every Friday, zeros included, but shows only the
numbers that can be counted honestly from the task list and log. It
is left out if none can be counted, instead of guessing.

**An empty calendar has set wording.** When nothing is on the
calendar, Today reads "Nothing on your calendar today."

**Scripted lines changed:**
- Setup screen closing line. Old: "All four working. You're set."
  New: "All tests passed. You're set."
- Morning Memo, new: "Nothing on your calendar today." for an empty
  calendar.

**Existing customers** see this after updating. Nothing needs a
manual refresh.

## v3.6.0 — 2026-09-10

**The Morning Memo test sends a real memo.** The setup check's
Morning Memo test, in Step 6 and on "Test my setup", no longer shows
a sample in the chat. It runs one real Morning Memo from the user's
own mail, calendar and to-dos and emails it to their inbox. Every
to-do is listed; to keep the test quick, only two items are worked,
the most research-heavy first. If mail cannot send, the test fails
rather than showing the memo on screen. Scheduled runs still do the
full work.

**Scripted lines changed:**
- Step 6, after the Morning Memo test. Old: "That's your Morning
  Memo. It'll arrive every day at 6am, with..." New: "Your Morning
  Memo is in your inbox now. It'll arrive every day at 6am, with..."
- Setup check, new fail line: "I can't send your Morning Memo by
  email yet."

**Existing customers** see this the next time they run the setup
check after updating. Nothing needs a manual refresh.

## v3.5.0 — 2026-09-10

**Connectors are picked before the sweep.** Step 3 now opens by
listing every connector switched on in the project and asking
whether any should be left alone. The user switches those off in the
connectors menu; the agent records them in ways-of-working, and no
run ever reads from them, Agent work included.

**Calendar contradictions wait for the Morning Memo.** The interview
no longer asks about calendar contradictions or conflicts. They are
written to tasks, and the first memos ask them under Needs your
input; double-bookings show as CONFLICT in Today. Contradictions with
mail are still confirmed in Step 5.

**The progress card reaches the end.** The card is updated at the
start of every step, moves to Step 6 before the tests, and fills
completely at the close. It could previously stall at Step 5, and it
was built never to fill its last step.

**Schedule my tasks.** Step 4 is now "Schedule my tasks", and the
four scheduled tasks are created there, right after the memo times
are stated, instead of after Step 5. The last step on the card is
now "Agent setup complete".

**Scripted lines changed:**
- Step 3, new: "Here's what's switched on for me right now: [list].
  Is there anything here you'd like me to leave alone? If so, switch
  it off in the connectors menu and tell me when you're done."
- Step 4 label. Old: "Tell me how you work." New: "Schedule my
  tasks."
- The schedule confirmation line keeps its wording and is now said
  in Step 4.
- Closing lines. Old: "Six of seven done. The seventh is my
  favorite, because it never really ends. Every Friday..." New:
  "That's all seven done, and your agent is set up. Every Friday..."
- Progress card: the last step "Let's keep building" becomes "Agent
  setup complete", and the finished card reads "Agent setup
  complete" instead of "Six of seven done".

**Missed in the v3.2.0 entry.** These interview changes shipped in
v3.2.0 but were not listed then: the agent introduces itself as
"your new personal assistant" instead of "your new chief of staff",
in the opening line and the sign-off; Step 5 gained the rule "Focus
on high priority items first"; and the guide's line "Never call them
briefs" was removed. That rule still stands in the memo procedure
and the project instructions.

**Existing customers** only see these changes in a new interview.
Nothing needs a manual refresh.

## v3.4.0 — 2026-09-10

**Agent work: the work happens before the memo.** A user's memo came
back with 8 of about 25 open items and one draft. The spec invited
both: nothing required a complete list, a fifteen-second rule pushed
cutting, and drafts were capped at two. A new scheduled task, Agent
work, runs at 5am and 7pm local, one hour before each memo. It reads,
sweeps mail and calendar, folds what is new into tasks, then takes
every to-do as far as it can go on its own: looks it up and links one
pick (RECOMMEND), drafts what is already true (DRAFTED), or flags
what needs the user's position (LET'S TALK). It is not finished until
every open item has a state, and a bare item needs a reason. The
memos then present the work, after a quick catch-up on mail from the
last hour; if Agent work did not run, the memo does the work itself.

**The to-do list is always complete.** Remaining to-dos lists every
open item, grouped by category and never cut. The fifteen-second
rule is gone, and Getting ahead's four-line cap no longer hides work:
anything else drafted or researched still shows its tag in the list.

**Drafting.** The agent drafts everything that qualifies and asks
only after two drafts in a row go untouched for two days. This
replaces the cap of two drafts in flight.

**The memo times change.** The Morning Memo moves from 6:45am to
6am; the Evening Debrief stays at 8pm. There are now four
auto-scheduled tasks: the Morning Memo, the Evening Debrief, Agent
work and the Friday 1:1. Moving a memo moves its Agent work run;
turning off the Evening Debrief stops the 7pm run.

**Scripted lines changed:**
- Interview, Step 4 defaults. Old: "Your Morning Memo arrives every
  day at 6:45am, and your Evening Debrief at 8pm the night before."
  New: "Your Morning Memo arrives every day at 6am, and your Evening
  Debrief at 8pm the night before. I'll do the prep work an hour
  before each one."
- Step 6, after the Morning Memo test: "6:45am" becomes "6am".

**Existing customers** keep their current memo times and have no
Agent work task until they update and say "set up my schedules";
until then each memo does the work itself. Their project
instructions do not refresh on update: to have them name Agent work,
replace them with the current `templates/project-instructions.md`.

## v3.3.0 — 2026-09-10

**The Morning Memo has a new design**, revised after reviewing real
sends in the Gmail app on a phone. New section order: Today as a day
rail, Worth knowing, Needs your input, Getting ahead, Priority
to-dos, Remaining to-dos, then the footer. Three signal colors: pine
for what is the user's, purple for what is the agent's, amber for
conflicts. To-dos are one line with dates only in the grey slot, and
the email build rules survive phone mail apps. The Evening Debrief
is shorter.

**The agent works the list before writing.** Every run reads,
sweeps mail and calendar, folds what is new into tasks, then takes
each to-do as far as it can go on its own: looks it up and links one
pick (RECOMMEND), drafts what is already true (DRAFTED), or flags
what needs the user's position (LET'S TALK). At most two unrequested
drafts in flight. Replies resolve by number.

**New `agent-comms-style.md`** in the daily-readout skill: how
write-ups for the user and emails drafted as the user look, the
tags, and when to draft without asking.

**The tasks file becomes the ledger.** Numbers match the memo, and
items carry tags, thread pointers and what was found. It adds
Priority today (three at most) and the questions put to the user.
There is no owner field anywhere any more.

**Templates.** The setup template says where context lives (five
places, topic files included), records the system the user is moving
off, and keeps per-user memo format overrides in place of "Memo
sections beyond the standard". The project instructions make saving
silent, let the agent work the to-do list in a session (reversible
work done and reported, anything that sends, spends or commits asked
first), and make "track X" a check at every memo run. Open questions
are asked one at a time and each domain is marked covered, partial
or untouched. The people template drops "Straight to the top" and
"Just noise".

**Removed from the memo procedure:** catching up a missing log line
and condensing the month, guidance on the long memory, the rule to
surface tomorrow's deadlines today, handing replies off to the 1:1,
pointing product feedback to support, and the rule against quoting a
private message back.

**The Friday block is two lines:** the weekly usage count and the 1:1
invite. The "one idea" is gone; the suggestion now comes only in the
1:1.

**Scripted lines changed:**
- Friday 1:1 invite. Old: "Let's have our 1:1 and find a few more
  things I can take off your plate. Open your agent in Claude and say
  'let's do our 1:1'." New: "Ask me in your [Agent Name] project in a
  Cowork session to have a 1:1, and let's take some things off your
  plate."
- Friday feedback line removed. It read: "And if anything about me
  is working or not working, drop a note to support@officeofone.ai.
  A sentence is plenty."
- Interview, Step 4. Old: "Change the wording, the owner or the
  date, tell me to drop one, or add whatever isn't there." New:
  "Change the wording or the date, tell me to drop one, or add
  whatever isn't there."

**Existing customers** keep the old memo until they update. Brain
files already in their project, including tasks and ways-of-working,
keep their old layout until refreshed from the new templates, and
their project instructions need a manual refresh: replace them with
the current `templates/project-instructions.md`.

## v3.2.0 — 2026-09-10

**Step 6 (Test me) now runs for every user.** Some users never
reached the setup tests. The step sat after a long reference section,
opened with a precondition, and started by asking for a project link
that desktop-app users don't have. Step 6 now follows Step 5
directly, always runs, and has its own opening line. If time is
short, Step 5 questions are cut instead. A user who wants to skip the
tests is asked once; if they still decline, they are told to say
"Test my setup" later, and onboarding still counts as complete.

**The project link is gone.** Users are on the Claude desktop app, so
there is no browser address to paste. The link capture, the LINK test
and the link in the Friday Morning Memo are removed. There are now
four setup tests: calendar, Morning Memo, Friday 1:1 and email.

**Step 2 asks for the pre-work output.** The interview no longer
hands out the prompt for Claude or ChatGPT. Users run it as pre-work
and paste the result.

**Step 5 draws on the full question pool.** The 1:1 question pool
moved into Step 5, so the first sitting covers as much as it can: up
to 10 questions, starting with Yesterday. Whatever is left goes to
the Friday 1:1. Household is a new domain, Family is now Extended
family, and Voice no longer asks for writing samples, which
conflicted with the rule that the agent never imitates the user's
writing. The separate household, roster, weekly-skeleton and
what-gets-dropped questions are removed, so "Straight to the top"
and "Just noise" are no longer asked during onboarding.

**Brain files are created when missing.** Step 5 checks that the
brain files exist before its first question, creates any that are
missing, and saves each answer before asking the next. Some users
had finished onboarding without them.

**Topic files.** When a subject has real substance, such as fitness
goals, the agent starts a topic file for it (fitness.md), organized
into categories and listed in ways-of-working. Dated actions stay in
tasks and people stay in people. A sensitive subject gets a file only
when the user named it themselves. The memos, memorialize, the 1:1
and agent-admin all read topic files, and forgetting deletes from
them.

**The Friday 1:1 is consistently one of three auto-scheduled
tasks.** Several files still said only the Morning Memo and Evening
Debrief were auto-scheduled. All of them now name the Friday 1:1 too.

**Scripted lines changed:**
- Step 2. Old: "Now, have you chatted with Claude or ChatGPT
  before?..." followed by per-assistant instructions and the prompt.
  New: "If you have used Claude or ChatGPT before, this is where you
  can provide me the output of the prompt you ran as pre-work."
- Step 5, new: "We'll pick up the rest of my questions at our Friday
  1:1."
- Step 6 opening. Old: "One thing I need from you first. Copy the
  address of this project from your browser and paste it here..."
  New: "Before we wrap up, let's make sure everything works. I'll run
  four quick checks: your calendar, your Morning Memo, our Friday 1:1
  and email."
- Step 6, new, for a user who wants to skip: "These checks are how we
  make sure your Morning Memo will actually arrive. Can we run them
  now?" and "No problem. Whenever you're ready, just say 'Test my
  setup'."
- Closing lines. Old: "Nothing inside it moves, and the link you just
  gave me keeps working." New: "Nothing inside it moves."
- Setup screen. Old: "All five working. You're set." New: "All four
  working. You're set."
- Friday Morning Memo 1:1 line: the version with a link is removed.

**Existing customers** keep the old interview until they update.
Their project instructions do not refresh on update. To have the
agent consult topic files at the start of every session, replace the
project's instructions with the current
`templates/project-instructions.md`.

## v3.1.0 — 2026-09-04

**The feedback address changed from `email@officeofone.ai` to
`support@officeofone.ai`.** It appears in six scripted lines the agent
says out loud, in the pre-filled `To:` line of the feedback email
users send themselves, and in the marketplace listing's owner field.

This is a scripted-line change, which is why it gets a version of its
own rather than riding along with a docs edit. Customers already set
up will keep telling people the old address until they update.

**Repository documentation added:** `CLAUDE.md`, `CHANGELOG.md` and
`DEPENDENCIES.md` now live here rather than in Drive, rewritten for a
branch-and-pull-request workflow.

## v3.0.0 — 2026-09-04

Withdrawn same day and superseded by 3.1.0 before general
availability. Listed here because it briefly existed; there is no
v3.0.0 tag.

Clean slate replacing the old 2.4.x line entirely. Cut from the 1.5.0
Drive working tree; the 1.5.0 and 2.x numbers were never released from
here.

**The plugin now runs standalone.** The MCP connector, the X-API-Key
custom connector step and `mcp.officeofone.ai` are all removed,
deliberately. An MCP version may come later. This is the breaking
change the major version signals: anyone on 2.4.x has a connector step
that no longer exists.

**Eight skills**, adding `one-on-one` for the Friday 1:1.

**Three scheduled tasks:** Morning Memo, Evening Debrief, Friday 1:1.

**`setup-check` now runs five real tests** — link, calendar, memo,
1:1, email — instead of reporting connector status.

**Feedback is written by the user**, not composed by the agent.

---

# Earlier history (Drive era, 1.x)

Kept for reference. These versions were released as folders in
`RELEASES/`, not as tags, and are not installable from this repository.

## v1.5.0 — 2026-09-04

Never released on its own. This is the working tree that became 3.0.0,
recorded here because everything below ships in the version customers
install today, and nothing else documents it.

The theme was closing gaps between the workshop deck and the plugin,
where a participant would see one thing on screen and a different
thing in their chat.

**`log.md` and `archive.md` are now installed during onboarding.**
The significant one. Both templates had existed since 1.2.0 and
`memorialize` wrote to them on every durable fact, but onboarding only
ever installed five brain files plus the project instructions. The two
memory files were never created, so the skill meant to fill them had
nothing to write into, and the promise of decisions going back months
had no storage behind it. Onboarding now installs them and seeds
`log.md` with its first line. New hard rule: every file in
`templates/` is installed during onboarding.

**The default agent name is Agent OOO.** "Chief" is retired. It had
survived in `templates/personality.md` and the Step 1 fallback line
while the deck had said Agent OOO for a while, so anyone who declined
to name their agent got a different name from the one on screen.

**The Morning Memo default is 6:45am**, matching the deck, the sample
memo and the readout format. Two files were still saying 6am.

**Step 3 is now "Confirm what's connected"**, not "Connect me to your
world". Connectors are set up before the interview, so Step 3 confirms
them and never sends anyone away to authorise something mid-session —
which is what desynchronises a room. A missing mail or calendar gets
one scripted sentence and no chasing.

**The Friday 1:1 is actually scheduled.** Step 7 previously created
two scheduled tasks while `setup-check` tested for three and the deck
promised a weekly 1:1. It now creates all three and verifies them
before moving on.

**"Set up my schedules" works as a recovery phrase**, handled by both
`onboarding-interview` and `setup-check`. It checks which of the three
exist and builds only what's missing — the fix for an interview that
died between steps 6 and 7.

**`setup-check` test 3 confirms both daily schedules**, not just the
Morning Memo, and test 4 confirms the Friday schedule exists before
running its live question. Adds a "Set up my schedules" screen and a
nudge on the Status screen when the count is under three.

**The project link has a fallback.** A user who cannot produce the URL
in Step 6 gets one scripted line and the tests carry on, instead of
stalling the step.

**"Resume the interview" is named in the skill.** The resume path
already existed; nothing had told the user the phrase.

**Closing lines ask the user to rename their project** from *My Agent*
to their agent's name, and reassure them the link survives it.
Everyone in a workshop starts at *My Agent*, so the room can follow
along.

## v1.4.0 — 2026-09-04

Onboarding gets its progress card fixed and its scripts marked up.
No change to what onboarding asks or in what order.

**The progress card was showing the wrong step.** SKILL.md told the
agent to pass the number of steps COMPLETED; the template reads that
number as the step now IN PROGRESS, and renders "Step 3 of 7" with
only 1 and 2 ticked. The two files disagreed, so finishing step 3
produced a card that said step 3 was still open. `[[STEP]]` is now
defined once, in both files, as the step now in progress.

**The card renders at the start of a step, not the end.** It is a
progress indicator, so it should appear when the work begins.

**A card that does not visibly change is a bug.** New rule: never
re-send an identical card, and never deliver it as a repeated file
attachment under the same filename. Some clients cache that and show
the user the same card every time, which reads as the interview being
stuck.

**"Building your brain" is now "Building your agent"**, on the card,
in the fallback text line, and in the skill's own headings. The
internal files are still called brain files; that name was never
user-facing and has not changed.

**Bold is now part of the script.** Every step opens with its
progress card label in bold on its own line, so the words on the card
and the words the user reads are the same. Inside every scripted
question the operative ask is bold and the explanation and
recommendation around it stay plain. Whole lines are never bolded.
This is what makes a memo-length question answerable on a phone
without re-reading it.

**Onboarding stops suggesting connectors.** The Connector Report
listed what the user had and then what they "might also enjoy". That
turned minute four of the relationship into a setup chore list. It
now lists only what is connected, plus a sentence or two on what that
lets the agent see. A connector the user lacks surfaces later, in the
1:1, at the moment it actually blocks something.

**Step 4 stops asking about logistics and states them instead.**
Four of the five ways-of-working questions are gone. Email drafting,
calendar adds, invite rules and memo scheduling are now defaults the
agent announces:

- Emails and calendar invites are drafted for confirmation.
- Invites go to the user only until they name someone.
- The Morning Memo is every day at 6am local.
- The Evening Debrief is every day at 8pm local.

Then one offer, "Anything you'd change about that?", and one real
question, the to-dos. The reasoning is the same for all four:
nobody can sensibly choose a memo time before they have seen a memo,
or decide how much autonomy to hand an agent before watching it do
anything. Asking produces an arbitrary answer the user then lives
with.

**The to-do question stops starting from a blank list.** It used to
open with "where do they live today?" and pull a few items across.
People freeze on a blank list and hand back whatever they thought
about that morning, so the step produced three items and no signal.

It now runs in three beats. The agent shows four or five items it
derived from the Step 3 sweep, filtered hard: an action the user owns
plus a real date signal, and never a newsletter, promotion, receipt,
delivery notice or digest. Then it invites corrections and additions,
not just deletions, because the user has to be able to reword,
reassign, redate or drop anything the agent surfaced, and their
wording wins. Then it asks the only question no connector can answer:
"what's on your list that isn't written down anywhere?" That is the
mental load, and asking it against a list rather than a blank is what
makes the recall work. "Where do your to-dos live today?" moves last
and shrinks to inventory.

Derived items stay proposals until answered. Corrected ones count as
stated, untouched ones stay labeled derived, dropped ones are deleted
and never resurface. The Step 3 sweep now retains candidate action
items for this, silently.

**A date is not automatically a calendar entry.** New rule in
readout-format.md, and applied at capture time in the capture skill.
Most of what arrives from schools, clinics, leagues and admin has a
date and needs nobody anywhere at that time. Those are dated action
items: they live in tasks.md, the memo surfaces them the day before
and the day of, and they stay off the calendar. A calendar entry is
for something a person physically attends, at a time, in a place.
Filling a calendar that is already mostly other people's commitments
with things the user does not attend makes the one surface they check
less readable.

One notice often produces both, and they are separate records. A
Thursday math test is an action item ("Review with Sam for
Thursday's math test", due Wednesday) and no calendar entry. A
Saturday game is a calendar entry, plus an action item only if
something must happen first. Being unsure which is a reason to
propose both and let the user drop one, never a reason to record
neither.

Priorities remain not a third kind of record: a dated action item is
promoted by the existing ranking rules when its date arrives.

**Offers name their levers.** Both change offers used to read
"anything you'd change about that?", which sounds generous and lands
as work: the user has to re-read four sentences and work out which
parts were settings. Both now ask "want to change the times, the
days, or who else goes on your invites?" There is a general rule in
the guide now: an offer to change something always names what can be
changed.

**The defaults are offered again after the Morning Memo test**, in
Step 6, which is the first moment the user has evidence. Any change
is written to ways-of-working.md and to the scheduled tasks before
onboarding finishes. That is now the real decision point; Step 4 is
just disclosure.

No action needed for existing users. Anyone mid-interview finishes on
the old wording; the next interview uses the new one.

## v1.3.0 — 2026-09-03

The largest change since 1.0.0. The daily drip becomes a weekly 1:1,
the briefs become the Morning Memo and the Evening Debrief, and
onboarding grows a testing step.

**New names.** Users now receive a **Morning Memo** and an **Evening
Debrief**. Nothing user-facing says "brief" any more. Older trigger
phrases ("run my daily brief", "Test daily summary") still work, so
anyone trained in an earlier workshop is not stranded.

**New skill: `one-on-one`.** The weekly sitdown, invited from the
Friday memo and available any time the user asks. No question limit;
the user ends it. Questions come from the pool and from what actually
happened that week. Also carries one capability worth knowing and one
suggestion, and it is where the user reshapes their memo.

**The daily question is gone.** The memo is logistics only. The single
question it asks is "anything else I should know?"

**Onboarding is seven steps and thirty minutes.** Step 6 is "Test me":
project link, calendar write, Morning Memo, the 1:1, and email, run
live. A failed test reports but never blocks finishing. Step 7 is the
1:1 and never fills.

**Brain files are written as you go**, not batched at the end. An
interview interrupted at step 3 now resumes instead of restarting.

**The Evening Debrief is auto-created**, with only its time asked
(default 8pm). Agent-admin can turn it off permanently.

**Memo format rebuilt around replying inline.** Flat lines, no tables.
Action items numbered; priorities marked, not numbered; calendar never
numbered. Every priority and action starts with a verb. New sections:
Priorities with their ranking reason, Needs your input for blocking
questions, Remaining action items grouped by categories derived from
that person's life, and a Sources line that counts what the memo was
built from without characterising it.

**Personality is fixed at install** — professional, concise, friendly,
warm — and the three personality questions are gone from onboarding.
Users change it any time by asking.

**No sensitive-categories list.** The agent captures what the user
tells it. It never asserts a sensitive inference; it asks about the
observable thing instead. Life events are recorded as logistics, never
as meaning. Nothing sensitive leaves the project.

**Feedback goes direct.** The Friday 0-5 pulse is removed. The Friday
memo carries one line pointing at email@officeofone.ai; the user
writes it themselves. The setup email in Step 6 is the only note the
agent drafts, and it is shown in full and sent only on a yes.

**On brand.** The progress card and all email output now use the Office
of One palette, deep green and cream, per the new style guide in
05-Brand. The orange from earlier artwork is gone.

**EXISTING USERS NEED A MANUAL REFRESH.** `project-instructions.md`
changed, and onboarding only installs it when it is not already
present. Anyone set up before this release keeps the old instructions
until they replace them by hand, which means their agent will not know
about the 1:1 and will still call things briefs.

## v1.2.0 — 2026-09-02
Memory no longer depends on a session ending cleanly. It usually
doesn't: people close the app, get interrupted, run out of battery,
and anything waiting for a tidy ending was being lost.
- `memorialize` now writes as things happen — a decision, a new fact,
  a correction — rather than saving once at the end. Corrections in
  particular are written the moment they're given. It writes silently
  mid-conversation and only confirms when the user explicitly asked
  it to save something.
- `daily-readout` is now the safety net. Before writing the morning
  brief it checks whether yesterday's line exists and fills it in if
  a session was interrupted, and rolls the previous month into the
  archive if that hasn't happened yet. Silently, never in the brief.
- One line per day rather than per session; a bigger event later in
  the day rewrites the line rather than adding a second.
- The evening brief also fills today's line if nothing was recorded.

No action needed for existing users.

## v1.1.0 — 2026-09-02
Long memory now actually works. `log.md` and `archive.md` shipped in
1.0.0 but nothing wrote to them or read them, so they stayed empty.
- `memorialize` writes a dated line per session to `log.md`,
  condenses the previous month into `archive.md` at the start of each
  new month, and compresses months older than six months
- `agent-admin` draws on both files for "what do you know about me";
  "forget this" now deletes from them too
- `daily-readout` may reference the long memory when today connects
  to something past, sparingly and in one line
- Templates rewritten with their format and their writer named

## v1.0.0 — 2026-09-01
First numbered release. Fully self-contained: no server, no external
connector required. Seven skills, eight brain templates, the Building
Your Brain progress card, the drip queue, and the warm-register
interview scripts. Default agent name is "Office of One Agent".
