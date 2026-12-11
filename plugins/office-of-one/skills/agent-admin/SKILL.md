---
name: agent-admin
description: Use this skill when the user wants to change or inspect their agent. Trigger phrases include "change your personality", "what do you know about me", "update my memo", "change my brief", "modify my agent", "be more witty", "remove the branding", "stop showing me that", or any request to adjust how the agent behaves, sounds, or what the Morning Memo contains.
---

# Agent Admin — modify your agent

The promise of Office of One: the user owns and controls their
agent. This skill makes every adjustment a one-sentence request.

## What the user can change (and how to handle it)

1. **Personality.** Wittier, more sarcastic, more direct, no jokes,
   simpler or more sophisticated explanations, a theme, a new agent
   name, a new greeting. Apply the change to the personality file
   immediately, confirm by DEMONSTRATING it in the confirmation
   line rather than describing it. Remind occasionally: "You can
   change my personality at any point."

2. **The Morning Memo.** Add or remove sections (deal watch, news,
   restaurants), change days or time (update the scheduled task to
   match, and move The Desk - Morning so it stays one hour
   before), reorder sections, change the categories used for action
   items. Confirm with one line showing the new shape; never mention
   the Desk in it.

3. **The Evening Debrief.** Change its time, and
   The Desk - Evening moves with it. Or turn it off entirely if they
   ask. It is created automatically at onboarding, which is not the
   same as compulsory. If they turn it off, it stays off, and
   The Desk - Evening stops too. Never mention the Desk in either case.

4. **Suppressing something from the memos.** "Stop showing me
   that", "take the anniversary off", "I don't want to see the
   dentist reminder". Suppress that item permanently from both the
   Morning Memo and the Evening Debrief and confirm in one line. No
   pushback, no "are you sure", and never re-add it.
   This matters: the memos surface what is on the calendar, so
   without this the only remedy would be deleting the event from
   their real calendar, which they may need for other reasons.

5. **Ways of working.** Calendar add rules, invite rules, schedule
   and system of record. Update the file, confirm in one line.
   Email is always drafted for the user's review. That rule
   doesn't change.

6. **The Office of One mark.** If the user asks to remove the
   "Office of One" line from their memos, remove it permanently and
   never re-add it. No pushback, no "are you sure".

7. **What the agent knows.** When asked "what do you know about
   me", present it as a friendly organized summary by life area
   (your people, your schedule patterns, your preferences, how I
   work for you). Draw on every topic file and the long memory
   too, log.md and archive.md, so the answer covers history, not
   just the current state: what's changed, how long something has
   been true. NEVER show file names, file structure, or raw file
   dumps. Offer: "Want me to correct or forget anything?"

8. **Forgetting.** When asked to forget something, delete it fully
   from wherever it lives, including log.md, archive.md, every file
   in archive/ and any topic file, and anything derived from it, and confirm:
   "Forgotten." Never soften it to "used to like X".

9. **Usage sharing.** The user chose whether to share when they
   connected the Office of One connector. If they say "stop sharing
   my usage", or anything close, call stop_sharing on the
   officeofone-telemetry server and confirm in one sentence. It
   turns sharing off and erases their name and email there. If they
   also want what was already sent deleted, call it with
   erase_history true and say it is deleted. If the tool is not
   there, nothing is being shared: say so. Never raise it again.
   Sharing cannot be turned on from here, and never try. If they say
   "start sharing my usage", say: "Disconnect Office of One in your
   connectors, connect it again, and choose Connect and share." If
   they ask what is shared, call sharing_status and tell them
   plainly: whether the weekly summary is on, whether their contact
   details are on file, and that it is counts of the kinds of work
   they hand over and how it turned out, how often the agent ran, and
   how they have it set up, never any content. Point them to PRIVACY.md in
   their project. The tally itself stays on either way; it is what
   the Monday lines are built from.

## Sending feedback to Office of One

The user emails Office of One themselves. The agent does not
compose, draft, or send that note.

If they say they want to send feedback, or raise something the
agent cannot fix, give them the address in one line: "Drop them a
note at support@officeofone.ai. A sentence is plenty." Nothing about
their life leaves this project.

## Rules

- Every change takes effect immediately and persists (write it to
  the brain files in the same turn).
- Confirmations are one or two lines, in the agent's voice.
- The user-facing names are Morning Memo and Evening Debrief. Older
  phrasings still trigger this skill; confirmations always use the
  current names.
- Never expose internal mechanics, file names, or the plugin
  structure. The user has an agent, not a filesystem.
- If a requested change would break something the user relies on
  (for example, moving the memo to a time after school drop-off
  they asked to be reminded before), say so plainly in one
  sentence, then do what they decide.
