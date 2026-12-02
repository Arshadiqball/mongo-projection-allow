# mongo-projection-allow

People returning only fields the API may show.

Every projected field is on the API list.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/mongo-projection-allow
```

Manual:

```bash
cp -r skills/mongo-projection-allow ~/.claude/skills/mongo-projection-allow
```

## Command

```bash
python skills/mongo-projection-allow/scripts/check.py check skills/mongo-projection-allow/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
