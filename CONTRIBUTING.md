# Contributing

Thanks for your interest in this project.

## Before a pull request

1. Create a separate branch for your change.
2. Run the checks that apply to the repository:

```bash
python -m compileall -q .
```

Every command you run must exit `0`.

## Rules

- One pull request, one logical reason.
- Keep the change small and describe what it fixes or adds.
- Do not commit secrets, real domains, IP addresses or personal data. Use `example.com`
  and placeholder values such as `<api-key>`.
- Follow the existing style of the code and the language of the document you edit.
- Update [README.md](README.md) when behaviour, installation or usage changes.

## Commit messages

Use short, imperative messages, for example `docs: fix installation section` or
`fix: handle empty input`.

## Reporting a bug

Open an issue with the version or commit, the exact command, the exit code and the output
without secrets.
