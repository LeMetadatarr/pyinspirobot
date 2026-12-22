# pyinspirobot
<!-- agent-hint
covers: what pyinspirobot is, how to install it and one first request
source: pyinspirobot/__init__.py, pyproject.toml
generated: no
verify: python ../.github/scripts/check_examples.py
see: docs/index.md
-->

pyinspirobot is a Python client for [InspiroBot](https://inspirobot.me), a site that makes images with a generated quote. It gets the URL of a new image, or the image bytes. It needs no key.

It does not read the text of the quote, search old images or make other kinds of output of the site.

## Terms

The terms of InspiroBot were not read, so this page states no limit and no permission. Read them on the [site](https://inspirobot.me) before you share or sell an image. The `robots.txt` of the site has no rules.

## Install

You need Python 3.11 or later. pyinspirobot is not on PyPI, so install from a clone.

```bash
git clone https://github.com/LeMetadatarr/pyinspirobot
cd pyinspirobot
uv venv
source .venv/bin/activate
uv pip install --prerelease=allow .
```

## Quickstart

```bash
python -c 'from pyinspirobot import get_image_url; print(get_image_url())'
```

It prints the URL of a new image, so your URL differs each time. The [client page](docs/client.md) has an example that runs offline.

## Documentation

| Page | What you get there |
| :--- | :--- |
| [Documentation index](docs/index.md) | The reading order |
| [Get an image](docs/client.md) | Calls, errors, timeout and proxy |

## License

MIT, as the `LICENSE` file states.
