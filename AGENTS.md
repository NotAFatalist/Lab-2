# AGENTS.md — how to work in this repository

Laboratory work No. 2 on Python: CSV parsing, book search, bibliography generation and XML parsing.

## Quick start

```bash
git clone https://github.com/NotAFatalist/Lab-2.git
cd Lab-2
python main.py
```

Run `python main.py` to start the project.

## Checks

python -m compileall -q .

The command must exit `0`. A check that examined nothing is not a pass.

## Rules

1. Keep changes small; one commit, one reason.
2. Do not invent facts, versions or numbers: take them from a command or a file.
3. No secrets, machine paths or personal data: use placeholders.
4. Text files are UTF-8 without BOM and use LF line endings.
5. Update [README.md](README.md) and [CHANGELOG.md](CHANGELOG.md) when behaviour or usage changes.

## Do not

- Commit API keys, tokens or local absolute paths.
- Rewrite unrelated code or delete existing material without a reason.
- Rename the default branch.
