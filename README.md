# kafka-retention-lock

People setting retention from the topic policy.

The retention number is the one in the policy.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/kafka-retention-lock
```

Manual:

```bash
cp -r skills/kafka-retention-lock ~/.claude/skills/kafka-retention-lock
```

## Command

```bash
python skills/kafka-retention-lock/scripts/check.py check skills/kafka-retention-lock/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
