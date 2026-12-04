# AGENTS.md

This repository holds `pdf-metadata-enhancer`. It is a Python CLI that embeds DOI metadata into PDFs. A Quarto site documents it.

Specification: Quarto stack. This file keeps the sections that apply here.

## 1. Tooling

- Use `uv` for Python. Commit `uv.lock`.
- Run tests with `uv run python3 run_tests.py`.
- Lint and format Python with `ruff`.
- `package.json` holds the document gate. Run `npm run check`. Run `npm run format` to fix.
- Write commits with `npm run commit` (commitizen).
- Generate changelog entries with `npm run changelog`.
- Use `quarto` to render the site. Do not render or publish in an agent session unless the maintainer asks.

## 2. Standards

- Use [SemVer 2.0.0](https://semver.org/) for versions.
- Use [Conventional Commits 1.0.0](https://www.conventionalcommits.org/en/v1.0.0/) for commit messages.
- Use [Contributor Covenant 2.1](https://www.contributor-covenant.org/version/2/1/code_of_conduct/) as `CODE_OF_CONDUCT.md`.
- Code license: AGPL-3.0. Data license: CC BY 4.0.

## 3. Code

- Keep `_site/` and `.quarto/` untracked.
- Put source in `src/`, tests in `test/`, and the SGB metadata snapshot in `sgb/`.
- Never commit PDFs, personal DOI lists, or credentials.
- Run the tests and `npm run check` before each commit.

## 4. GitHub Workflow

Use a topic branch and a pull request. PR title: a Conventional Commit. One logical change per PR.

## 5. CI/CD Security

Follow [secure use of Actions](https://docs.github.com/en/actions/reference/security/secure-use).

- Set `permissions: contents: read` at the top level. Widen it per job only where needed.
- Pin an action to a full commit SHA. Let Dependabot bump it.
- Never interpolate `github.event.*` into `run:`. Pass it through `env:`.

## 6. Publishing

A GitHub Actions workflow publishes the site from `main`. Never publish by hand. Pin the Quarto version in the workflow.

## 7. Tools

Use `rg` for text search. Use `fd` for files. Use `pdftotext -layout` and `qpdf` for PDFs. Use `jq` for JSON.
