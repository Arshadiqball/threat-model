# threat-model

People listing threat categories for a feature.

Every category is spoofing, tampering, repudiation, disclosure, denial, or elevation.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/threat-model
```

Manual:

```bash
cp -r skills/threat-model ~/.claude/skills/threat-model
```

## Command

```bash
python skills/threat-model/scripts/check.py check skills/threat-model/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
