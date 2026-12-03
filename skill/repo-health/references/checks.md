# Checks, weights and grades

| Id | Category | Weight | Passes when |
| --- | --- | --- | --- |
| DOC001 | docs | 10 | A README (`README`, `.md`, `.rst`, `.txt`, `.markdown`) at the root has at least 100 words. |
| DOC002 | docs | 10 | A license file at the root: `LICENSE`, `LICENSE.md`, `LICENSE.txt` or `COPYING`. |
| DOC003 | docs | 5 | A contributing guide (`CONTRIBUTING`, `.md`, `.rst`, `.txt`) at the root, in `.github/` or in `docs/`. |
| DOC004 | docs | 10 | `SECURITY.md` at the root, in `.github/` or in `docs/`. |
| TST001 | tests | 10 | A file named `test_*.py`, `*_test.py`, `*_test.go`, `*.test.ts` or `*.spec.ts`, or a directory called `tests`. |
| CI001 | ci | 10 | A file under `.github/workflows/` or a `.gitlab-ci.yml`. |
| CI002 | ci | 5 | One of those CI files contains `pytest`, `npm test`, `go test`, `tox`, `nox` or `make test`. |
| SEC001 | security | 15 | No tracked file looks like a secret: `.env`, `.env.*`, `*.pem`, `*.key`, `id_rsa`, `id_ed25519` (names ending in `.example` or `.sample` are fine). Needs `--tracked-files`. |
| SEC002 | security | 10 | Dependency update configuration: `.github/dependabot.yml` or `.yaml`, `renovate.json`, `renovate.json5`, `.renovaterc`, `.renovaterc.json`, `.github/renovate.json`, `.github/renovate.json5` or `.gitlab/renovate.json5`. |
| MNT001 | maintenance | 15 | The last commit is at most 365 days older than `--now`. Needs `--last-commit`. |

Total weight is 100.

## Score

- `total = (200 * passed + possible) // (2 * possible)`, where `passed` is the weight of passing checks and `possible` the weight of checks that were not skipped (round half up). If every check is skipped, the total is 0.
- Per-category scores use the same formula over the checks of that category: docs, tests, ci, security, maintenance.
- Grade: A at 90 or more, B at 80, C at 70, D at 60, otherwise F.

## Statuses

- `PASS` and `FAIL` count toward the score.
- `SKIPPED` means the data was not available (git facts not supplied) and the check is left out of both sides of the formula.

## Walk rules

- Symlinks and the `.git` directory are not followed or read.
- Files larger than 1,048,576 bytes are never opened; a README that large fails DOC001 with detail `too large`.
- More than 50,000 files, or more than 50,000 tracked paths, stops with a `too_many_files` error.
- Detail strings are limited to 200 printable characters.
