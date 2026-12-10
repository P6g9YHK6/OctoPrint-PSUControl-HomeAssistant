# Contributing

Bug reports, ideas and pull requests are welcome. For anything bigger than a small fix, open an issue first so we can agree on the approach. For bugs, the issue template lists the PSU Control settings to check and the logs to include.

## Running it

Install it into a test OctoPrint (a virtualenv with `pip install OctoPrint` is enough) from your checkout:

```bash
pip install -e .
octoprint serve
```

## Before opening a pull request

```bash
pip install ruff build
ruff check --isolated --select E4,E7,E9,F .    # must pass
python -m build                                 # must pass
```

CI runs the same, plus `node --check` on the settings script and actionlint. Also test the change against a real Home Assistant entity, with WebSocket on and off.

## Releases

1. Bump `version` in `pyproject.toml`
2. Tag it and publish a GitHub release with the changes

## Style

- Match the surrounding code
- Keep pull requests focused on one thing
- Contributions are under the [AGPL-3.0-or-later](LICENSE), same as the rest of the project
