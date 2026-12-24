# .github

Felles filer for repoene i hofstadnet. Retningslinjene står i
[hofstadnet/guidelines](https://github.com/hofstadnet/guidelines).

| Hva | Innhold |
|---|---|
| `profile/README.md` | Forsiden til organisasjonen på GitHub |
| `SECURITY.md`, `CONTRIBUTING.md`, `PULL_REQUEST_TEMPLATE.md`, `ISSUE_TEMPLATE/` | Standardfiler for repoer som ikke har sine egne |
| `workflow-templates/` | Arbeidsflytmaler under Actions → New workflow |
| `.github/workflows/` | Sjekkene for dette repoet: `workflow-security`, `dependency-review`, CodeQL, Scorecard og automatisk merge av Dependabot |

Dependabot oppdaterer både arbeidsflytene i `.github/workflows/` og malene i `workflow-templates/` i samme pull request.
Sjekken `workflow-security` stopper en pull request der malene har andre versjoner enn arbeidsflytene.
