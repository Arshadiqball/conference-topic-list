# conference-topic-list

Parents choosing topics that are already on the report.

Every topic is a phrase from the report.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/conference-topic-list
```

Manual:

```bash
cp -r skills/conference-topic-list ~/.claude/skills/conference-topic-list
```

## Command

```bash
python skills/conference-topic-list/scripts/check.py check skills/conference-topic-list/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
