# pg-shared-buffers-lock

People setting shared_buffers from the host note.

The shared_buffers number is the one in the note.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/pg-shared-buffers-lock
```

Manual:

```bash
cp -r skills/pg-shared-buffers-lock ~/.claude/skills/pg-shared-buffers-lock
```

## Command

```bash
python skills/pg-shared-buffers-lock/scripts/check.py check skills/pg-shared-buffers-lock/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
