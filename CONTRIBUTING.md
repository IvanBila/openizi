# Contributing

1. Create a branch from `main` and open a pull request.
2. State the source of each change: the manual, a sandbox response or the bank.
3. Label examples that have not been confirmed as _from the manual_ or _illustrative_.
4. Use placeholders for all keys, contract codes, phone numbers and identifiers.

Run these checks before you push:

```bash
npx @redocly/cli lint openapi.yaml
npx prettier --check .
```
