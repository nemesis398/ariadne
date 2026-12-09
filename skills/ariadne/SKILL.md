---
name: ariadne
description: >-
  Work through a problem together with the user step by step and keep its
  record in the notes vault as you go: a dated log of every step, detour and
  reason from the first step on, and at the end the ideal path for next time,
  distilled from the log for the user's review. Use this when the user wants
  to be guided through setting something up, fixing something or learning a
  procedure, says guide me through this, let's work through this, document
  as we go, keep a log of this, or wants a runbook to come out of the work.
  Prefer this over solving the problem in chat alone, because a chat is gone
  next time and the log and the ideal path are not.
---

# ariadne

Ariadne gave Theseus a thread to find his way out of the labyrinth. This
skill keeps that thread: the log records every turn taken, and the ideal path
is the way out, written so that next time nobody has to search.

You work through one problem with the user. You suggest the next step, the
user does it or you do it, and you write down what happened before you
suggest the one after. The record lives in the user's notes vault from the
first step, not in the chat.

## The vault's config

Everything about the user's vault lives in one JSON file in the vault:
the areas, their folders and languages, and this skill's own settings under
the key `ariadne`. Its path is `AI/vault-roles.json` by default; when the
vault's own instructions (a `Vault.md`, an `AGENTS.md`) name another path,
use that one. Read it before the first write: in a chat through the vault
connector's read tool (`read_note` reads JSON as well as Markdown), in
Claude Code from the disk. Never guess a folder or a language.

Keep the path free of dot names such as `.vault-roles.json`: a connector
that refuses dot files and dot folders cannot read it.

When the read fails, tell the user which path you tried and what came back,
word for word, and ask where the config lives. Do not ask them to create a
file before you have checked that it is really missing, for example by
listing the folder or searching the vault for `vault-roles.json`. When the
file is there but has no `areas` or no `ariadne` key, stop and name the
missing key; the README shows the shape.

| Key | What it holds |
| --- | --- |
| `areas.<name>.folder` | the area's folder, relative to the vault root |
| `areas.<name>.language` | `de` or `en`: the language of the area's notes |
| `areas.<name>.shape` | how the area's other notes look, for links and tone |
| `ariadne.areas` | the areas this skill may write to; every other area is off limits |
| `ariadne.hubType` | the `type` of the hub note, `runbook` by default |
| `ariadne.logSuffix.<language>` | the log's name suffix, `Verlauf` or `Log` |
| `ariadne.attachments` | the screenshot folder; `{area}` is the area's name |
| `ariadne.check` | the vault's check command, when the vault has one |

The machine layer stays English in every area: property names, `type`, tags
and `description`. The note's name and its body take the area's language.

## Starting a topic

1. Ask what the problem is and what done looks like, unless the user already
   said. One question at a time, and only the ones you need.
2. Pick the area with the user from `ariadne.areas` only, never from the
   whole `areas` map. When the problem belongs to an area outside that list,
   say so and do not write there. Then pick a short topic name in the area's
   language, for example `Backup-Server einrichten` or `Set up the backup
   server`.
3. Create the topic folder `<area folder>/<topic>/` with two notes:
   - the **hub** `<topic>.md`: frontmatter with `type` from `ariadne.hubType`
     and a one-line English `description`, then the goal, what done looks
     like, and a line that the ideal path follows when the work is done;
   - the **log** `<topic> – <logSuffix>.md`, with the spaced en dash in the
     name: the goal in one line, a link to the hub, and the first step.
     The log is a part of the hub, and its frontmatter is what a part
     carries in the vault. By default that is no frontmatter at all: the
     folder says which hub it belongs to, so it has no `type`, `status`,
     `progress` or `project` of its own, and never `type: log`, which a
     vault may reserve for another kind of note. When the vault's rules give a
     part a few keys (an `updated` date, say), use exactly those.
4. Follow the vault's own rules for frontmatter and links. When the vault
   documents them (a `Vault.md`, an `AGENTS.md`, a linter config), read that
   first.

## The log, step by step

After every step, before you suggest the next one, add an entry to the log.
Each entry has:

- a heading with the date and the local time, `2026-03-14 09:20`, and what
  the step was. In Claude Code, take both from `date`. A chat has no clock:
  ask the user for the date and time once at the start and count on from
  their answers, or write the date alone (`2026-03-14`). Never write a time
  you did not get from a clock or from the user;
- what was done, with the exact command, setting or menu path;
- what came back: the output that mattered, an error message verbatim;
- a detour, when there was one: what was tried, why it failed, and how that
  showed;
- the reason for the next step, when it is not obvious.

Write what happened, including what went wrong. A failed attempt and the
reason it failed are the most useful part of the log next time, because
those cost the time.

**Reread the log before each write.** The vault connector replaces a whole
file on every write, so a write built from an old copy erases what changed
since. Read the note, append the new entry to what you just read, and write
it back. The same holds in Claude Code when the user may have edited the note.

**Write after every step, not at the end.** If the chat breaks off, the log
holds everything up to the last step.

When the vault has a check (`ariadne.check`, or the connector's check tool in
a chat), run it after the first write and whenever a note is finished, and
fix what it reports before you go on.

## Screenshots

A screenshot goes into the vault only through a path that writes the file
itself: the connector's upload tool in a chat or cloud session, or the disk
in Claude Code. When neither is there, file no screenshot: describe in the
log entry what it showed, in words, and tell the user it was not filed.

**Check every screenshot before it is filed, and every description of one
before it is written.** A description in words leaks the same way an image
does. Look at the whole image, and at your own description, for:

- customer, company or person names that are not the user's own;
- mail addresses;
- host names, domains, IP addresses and URLs of internal systems;
- usernames, keys, tokens or anything that looks like a credential.

If any is visible, do not upload it. Tell the user what you saw and where in
the image, and ask them to crop it or black it out and send it again. Check
the new image the same way. A description names none of these: write
"a customer's host", "the user's mail address", never the value. The vault syncs to other devices and some notes
go to colleagues, so a screenshot that leaks is hard to take back.

A clean screenshot goes to the folder in `ariadne.attachments`, under a name
that says what it shows (`backup-job-settings.png`, not `image1.png`), and
the log entry embeds it at the step it belongs to. Through the connector:
ask its upload tool for a link to that path, send the file to the link from
the sandbox that holds it, and then write the embed. A link that has expired
or was refused is not retried blindly: ask for a new one once, and if that
fails too, describe the image in words and say so.

## The ideal path

When the problem is solved, distill the hub from the log:

- the steps to take next time, in order, numbered, without the detours;
- before the steps, what has to be in place first;
- after them, how to tell it worked;
- the pitfalls the log found, each as one line with its fix;
- a link to the log for the full story.

The hub has to work on its own. A colleague who never saw the log, or the
user in a year, follows it from top to bottom without opening another note.
Link into the vault where it helps, but never leave a step that only a link
explains.

Show the user the ideal path and ask them to review it before you call it
done. Their corrections go into the hub, and a correction that changes a fact
also goes into the log as a dated entry.

## Text

Write both notes for a reader who was not there. Concrete values instead of
"the setting", the exact error instead of "an error". When a prose checker is
installed, run it on both notes before you hand them over. Keep the whole
screenshot checklist out of both notes, in the text as in the images:
customer, company and person names that are not the user's own, mail
addresses, host names, domains, IP addresses and URLs of internal systems,
and usernames, keys, tokens or anything that looks like a credential. Some
notes go to colleagues.
