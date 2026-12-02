---
name: conn-no-password
description: "Checks that a connection note names the host and port from the spec and does not contain password=. Use when writing a Postgres, MySQL, or Mongo connection note."
license: MIT
---

# Connection string

The port is the one in the spec. The note does not contain password=.

This is for People writing a connection note without pasting a password. The script is the gate. Fix the draft until `pass` is true. Do not send, post, file, or submit it.

## Ask for

Paste the spec, schema, or allow list first. The draft may use only names and numbers copied from it.

Do not invent numbers, names, dates, or quotes. If an input is missing, ask for it.

## Draft

Use this shape. The file `examples/input.json` is a passing example.

```json
{
  "spec": "spec database host port 5432",
  "anchor": "database host",
  "draft": "The database host is db.internal on port 5432."
}
```

## Check

From this skill directory:

```bash
python scripts/check.py check input.json
```

Read `pass` and `violations`. If `pass` is false, change the draft and run the script again. Do not delete a violation to make it pass.

## Show this, then stop

Show the draft and the spec line it came from. Do not deploy, merge, or run it against production.

Ask: Ship it, or change it?
