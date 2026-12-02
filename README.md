# conn-no-password

People writing a connection note without pasting a password.

The port is the one in the spec. The note does not contain password=.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/conn-no-password
```

Manual:

```bash
cp -r skills/conn-no-password ~/.claude/skills/conn-no-password
```

## Command

```bash
python skills/conn-no-password/scripts/check.py check skills/conn-no-password/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
