# pyinspirobot

Python client for the InspiroBot image generator. One module.

## Map

| Path | Holds |
| :--- | :--- |
| `pyinspirobot/__init__.py` | `InspiroBot` and the two module functions |
| `tests/` | Offline tests with recorded replies |
| `examples/basic_usage.py` | Script that asks the live site |

## Commands

```bash
uv venv
source .venv/bin/activate
uv pip install --prerelease=allow -e ".[test]"
pytest tests/ -q
git clone https://github.com/LeMetadatarr/.github ../.github  # once
python ../.github/scripts/check_examples.py
```

The examples of the README and `docs/` are checked by the shared checker in [LeMetadatarr/.github](https://github.com/LeMetadatarr/.github). CI calls it in `.github/workflows/docs.yml`.

## Rules

- Tests and docs checks send no request to InspiroBot.
- Each request has a timeout.
- Never edit `pyinspirobot/version.py` or `CHANGELOG.md`. The release workflows write them.
