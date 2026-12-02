---
name: kafka-retention-lock
description: "Checks that the retention milliseconds are the number in the policy. Use when writing a Kafka topic config."
license: MIT
---

# Kafka retention

The retention number is the one in the policy.

This is for People setting retention from the topic policy. The script is the gate. Fix the draft until `pass` is true. Do not send, post, file, or submit it.

## Ask for

Paste the spec, schema, or allow list first. The draft may use only names and numbers copied from it.

Do not invent numbers, names, dates, or quotes. If an input is missing, ask for it.

## Draft

Use this shape. The file `examples/input.json` is a passing example.

```json
{
  "spec": "policy retention ms 604800000",
  "anchor": "retention ms",
  "draft": "Set retention ms to 604800000."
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
