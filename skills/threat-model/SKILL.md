---
name: threat-model
description: "Checks that every category is one of the six review categories. Use when writing a threat model summary."
license: MIT
---

# Threat categories

Every category is spoofing, tampering, repudiation, disclosure, denial, or elevation.

This is for People listing threat categories for a feature. The script is the gate. Fix the draft until `pass` is true. Do not send, post, file, or submit it.

## Ask for

Paste the spec, schema, or allow list first. The draft may use only names and numbers copied from it.

Do not invent numbers, names, dates, or quotes. If an input is missing, ask for it.

## Draft

Use this shape. The file `examples/input.json` is a passing example.

```json
{
  "schema": [
    "spoofing",
    "tampering",
    "repudiation",
    "disclosure",
    "denial",
    "elevation"
  ],
  "used": [
    "spoofing",
    "tampering",
    "elevation"
  ]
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
