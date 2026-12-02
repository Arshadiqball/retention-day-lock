# retention-day-lock

People stating a retention window from the policy.

The day count is the one in the policy.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/retention-day-lock
```

Manual:

```bash
cp -r skills/retention-day-lock ~/.claude/skills/retention-day-lock
```

## Command

```bash
python skills/retention-day-lock/scripts/check.py check skills/retention-day-lock/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
