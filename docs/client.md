# Get an image
<!-- agent-hint
covers: the calls of pyinspirobot, what they send and return, and how errors, timeout and proxy work
source: pyinspirobot/__init__.py
generated: no
verify: python ../.github/scripts/check_examples.py
see: index.md
-->

Two calls give a generated image: one as a URL, one as bytes.

## Example

This example replaces the network call with made-up replies, so it runs offline and its output does not change.

```python
import requests

import pyinspirobot


def fake_get(url, params=None, timeout=None):
    reply = requests.Response()
    reply.status_code = 200
    reply._content = b"//generated.inspirobot.me/a/example.jpg" if params else b"made-up image bytes"
    return reply


requests.get = fake_get

bot = pyinspirobot.InspiroBot(timeout=5)
print(bot.get_image_url())
print(bot.get_image())
```

```text
https://generated.inspirobot.me/a/example.jpg
b'made-up image bytes'
```

To save an image, write the bytes of `get_image()` to a file that you open in `wb` mode.

## Calls

| Call | Returns |
| :--- | :--- |
| `InspiroBot(timeout=10)` | A client. `timeout` is in seconds, for each request |
| `get_image_url(season=None)` | The absolute URL of a new image, as `str` |
| `get_image(season=None)` | The bytes of a new image |

`pyinspirobot.get_image_url()` and `pyinspirobot.get_image()` do the same with a client of the default timeout.

`season="xmas"` asks for a Christmas image. Christmas images come from `generated.xmascardbot.com`. The client sends any other value to the site as it is, but it does not send an empty string.

`get_image` makes two requests: one for the URL and one for the file. It does not tell you the URL.

## Request

The client sends `GET https://inspirobot.me/api/?generate=true`, with `season` when you give it. The reply is the URL as plain text. The client adds `https:` or the site name to a relative URL.

## Errors

| Case | What you get |
| :--- | :--- |
| A network error, a timeout or an HTTP error | `requests.RequestException` |
| A reply that is not a URL, an empty reply included | `ValueError` |

The client does not retry and does not wait between calls. Add a pause when you make many calls.

## Proxy and session

The client calls `requests.get`, so it uses `HTTP_PROXY` and `HTTPS_PROXY`. You cannot give it a session.

---
[Home](index.md)
