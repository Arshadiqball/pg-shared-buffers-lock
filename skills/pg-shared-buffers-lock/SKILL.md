---
name: pg-shared-buffers-lock
description: "Checks that shared_buffers is the number in the host note. Use when writing a Postgres memory setting."
license: MIT
---

# shared_buffers

The shared_buffers number is the one in the note.

This is for People setting shared_buffers from the host note. The script is the gate. Fix the draft until `pass` is true. Do not send, post, file, or submit it.

## Ask for

Paste the spec, schema, or allow list first. The draft may use only names and numbers copied from it.

Do not invent numbers, names, dates, or quotes. If an input is missing, ask for it.

## Draft

Use this shape. The file `examples/input.json` is a passing example.

```json
{
  "spec": "note shared buffers 128",
  "anchor": "shared buffers",
  "draft": "Set shared buffers to 128."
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
