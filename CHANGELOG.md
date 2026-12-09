# Changelog

## 0.1.0

- The `ariadne` skill: works through a problem with the user, keeps a dated
  log in the vault from the first step, rereads the log before every write,
  checks each screenshot for names, mail addresses and host names before it
  is filed, and distills the ideal path from the log for the user's review.
- The vault's own folders, languages and note settings come from
  `.vault-roles.json` at the vault root; `config.example.json` shows its
  shape.
