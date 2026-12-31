# deploy-freeze-check

This project is now part of [recordlint](https://github.com/mertefekurt/recordlint) as `recordlint check deploy-freeze-check`. This repository is archived.

Check deployment plans for freeze windows, approvals, and rollback readiness.

It is a small command-line checker with no dependencies. Give it a file of short, plain-language records and it reports the ones that match a known problem.

## Checks

| Rule | Severity | Problem | Suggested fix |
| --- | --- | --- | --- |
| `freeze-active` | high | Deployment overlaps a freeze window | Get exception approval or reschedule |
| `missing-approval` | medium | Approval is missing | Record approver and change ticket |
| `unknown-rollback` | low | Rollback readiness is unclear | Attach rollback plan and owner |

## Install

Requires Python 3.11 or newer.

```bash
git clone https://github.com/mertefekurt/deploy-freeze-check.git
cd deploy-freeze-check
python -m pip install .
```

## Example

`examples/sample.txt` contains:

```text
deploy friday 18:00 freeze active approval missing rollback unknown
```

```bash
deploy-freeze-check examples/sample.txt
```

```text
# deploy-freeze-check report

- risk level: **high**
- score: `9`
- records scanned: `1`

## Findings

- **high** `freeze-active` in `line:1`: deployment overlaps a freeze window
  - next: Get exception approval or reschedule.
- **medium** `missing-approval` in `line:1`: approval is missing
  - next: Record approver and change ticket.
- **low** `unknown-rollback` in `line:1`: rollback readiness is unclear
  - next: Attach rollback plan and owner.
```

A record that passes every check looks like this:

```text
deploy tuesday 10:00 freeze clear approval change-board rollback documented
```

## Options

- Input can be plain text (one record per line), CSV, JSON, or JSONL. The format is taken from the file extension; override it with `--format`.
- `--json` prints JSON instead of Markdown, and `--out FILE` writes the report to a file.
- `--fail-on low|medium|high` sets the lowest severity that fails the run (default: `high`).

Exit codes: `0` nothing at or above the threshold, `1` unreadable input, `2` findings at or above the threshold.

## Limitations

The rules are regular expressions over text ([rules.py](src/deploy_freeze_check/rules.py)). They recognise specific wording and do not parse real configuration or source files, so a clean report only means that none of these phrases appeared.

## Development

```bash
python -m pip install -e ".[dev]"
pytest
ruff check .
```

## License

[MIT](LICENSE)
