# ariadne

A [Claude Code](https://claude.com/claude-code) skill for guided
problem-solving in an [Obsidian](https://obsidian.md) vault. Claude works
through a problem with you one step at a time and keeps the record in the
vault while you work: a dated log of every step, detour and reason, and at
the end the ideal path for next time, distilled from the log for your review.

The name is the thread through the labyrinth: the log is the thread, the
ideal path the way out.

## What it does

- **One folder per topic.** The hub note is the ideal path (`type: runbook`
  by default), and a second note, `<topic> – Log` or `<topic> – Verlauf`, is
  the log, a part of the hub with no `type` of its own. Both are written in
  the area's language, and only in the areas the config allows.
- **Logs after every step**, with the date and the time from a clock (in a
  chat, which has none, the time you give it or the date alone), the exact
  command or setting, what came back, and the detours with their reasons. If
  a session breaks off, the log holds everything up to the last step.
- **Rereads a note right before replacing it**, the log and the hub alike,
  and merges your edits. A vault connector that replaces whole files would
  otherwise erase what changed since the last read.
- **Keeps a live status artifact** where the surface has artifacts: the steps
  done, the current step and what waits on you, built from the log alone.
- **Checks screenshots before filing them.** Personal data of third parties
  (customers, colleagues), customer data and credentials stop the upload, and
  the skill asks you to crop or black them out. Your own systems' host names,
  addresses and URLs stay verbatim, in the notes as in the images. Without an upload path, it
  describes the screenshot in words instead, and the description passes the
  same check.
- **Distills the ideal path** at the end: prerequisites, numbered steps,
  how to tell it worked, and the pitfalls, readable without the log. You
  review it before it counts as done.

## Install

In Claude Code, add the repository as a marketplace and install the plugin:

```text
/plugin marketplace add nemesis398/ariadne
/plugin install ariadne@ariadne
```

The skill is plain text and needs no runtime. On claude.ai it works through
a vault connector that can read and write notes; screenshots need the
connector's upload tool.

## Configuration

The skill reads one JSON file in your vault, `AI/vault-roles.json` by
default, or a path the vault's own instructions name. The file is shared
between vault roles: `areas` describes your vault, and each role has its own
key. [config.example.json](config.example.json) shows every key. Keep dot
names out of the path: a vault connector that refuses dot files cannot read
`.vault-roles.json`.

| Key | Meaning |
| --- | --- |
| `areas.<name>.folder` | the area's folder, relative to the vault root |
| `areas.<name>.language` | `de` or `en`, the language of the area's notes |
| `areas.<name>.shape` | a sentence on how the area's other notes look |
| `ariadne.areas` | the areas the skill may write to, a subset of `areas` |
| `ariadne.hubType` | the `type` property of the hub note |
| `ariadne.logSuffix.<language>` | the suffix of the log's name per language |
| `ariadne.attachments` | the folder for screenshots; `{area}` stands for the area's name |
| `ariadne.check` | an optional command that checks the vault |

When the file cannot be read, the skill names the path it tried and asks
where the config lives. Without `areas` or `ariadne` in it, the skill stops
and names the missing key.

## License

MIT, see [LICENSE](LICENSE).
