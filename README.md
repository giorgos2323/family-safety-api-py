# family-safety-api-py (Python API client)

Notes while building a Python API client for parents of teenagers.

## Why this page

Teens get friend requests from people with attractive photos. Show them how to check where a photo comes from.

## What I did

A thin `requests` client for a face-search or OSINT API: rate limiting, retries with backoff, caching by image hash, and a `normalise` helper. I do not hard-code endpoints or response fields; set them from the provider's API docs.

## Embed code used

```html
<script src="https://www.faceseek.online/widget.js" data-ref="YOURCODE"></script>
<p style="font:12px/1.4 sans-serif;text-align:center;margin:6px 0">Powered by <a href="https://www.faceseek.online/face-search" target="_blank" rel="noopener">FaceSeek</a> — free reverse face search</p>
```

## Run it

1. `pip install -e .`
2. Set `HOSTED_SEARCH_URL` and `HOSTED_API_KEY` from the provider's API docs.

```bash
python -c "from family_safety_api_py.client import HostedClient, normalise; print(normalise(HostedClient().search('me.jpg')))"
```

## Things I ran into

- Read the provider's terms and rate limits before you automate anything.
- Only search with photos you have the right to use.

## Next

- Async client
- Result export to CSV
- Typed response models

## Related

This repo is the local, do-it-yourself version. The hosted demo lives at https://huggingface.co/spaces/FaceOnLive/Face-Search-Online/.

Please search only for photos you have the right to use. Some notes on doing that properly are in [docs/NOTES.md](docs/NOTES.md).

MIT
