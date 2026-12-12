# Contributing

These standards apply to every repository in the cybersec-clinique organisation unless a repository sets out stricter ones. Contributions are accepted only from CyberSec Clinique staff and contracted engineers. See our [terms of use](TERMS.md) for ownership of contributions.

## Branches

- `main` holds released code only. Nobody pushes to it directly.
- Where a repository uses `develop` for staging integration, the same rule applies.
- Work happens on a short-lived branch named `<namespace>/TICKET-desc`, for example `feature/TILO-120-model-router` or `hotfix/CYB-042-header-fix`.
- Common namespaces: `feature`, `architecture`, `infra`, `security`, `integration`, `governance`, `research`, `test`, `hotfix`. Release branches use `release/X.Y.Z`.
- Never force-push a shared branch, and never delete `main` or `develop`.

## Commits

We use [Conventional Commits](https://www.conventionalcommits.org/). Include the ticket ID in the subject line:

```
feat(TILO-120): add provider health check
fix(CYB-042): correct cache header on contact page
docs(TILO-007): update runbook for restore
```

Keep commits focused. Write the subject in the imperative mood and keep it under 72 characters.

## Pull requests

1. Open a pull request for every change to `main` or `develop`.
2. Complete the pull request template, including the ticket ID, testing evidence and any known limitations.
3. Every pull request needs at least one approving review from someone other than the author. Security-relevant changes also need review from the security lead.
4. All checks must pass before merge. Resolve every review comment.
5. Prefer squash merges, and delete the branch after merge.

## Secrets and sensitive data

- Never commit passwords, tokens, keys, certificates or connection strings. Use the environment's secret store and commit only placeholder files such as `.env.example`.
- Never commit client data, forensic evidence, personal information or compromised credentials, including in tests and sample data. Use synthetic data.
- If a secret is committed, treat it as compromised. Report it to info@cybersec-clinique.co.za straight away and rotate it. Removing it from history is not enough.

## Code quality

- Write or update tests with every change.
- Run the repository's linters and formatters before pushing.
- Keep dependencies pinned and justify every new one in the pull request.
- Document behaviour changes in the repository's README or docs folder.

## Reporting problems

Use the issue forms in each repository for bugs and feature requests. Report security vulnerabilities privately as set out in our [security policy](SECURITY.md).
