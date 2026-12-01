---
name: hollyw-upscale
description: Upscale videos to 1080p or 4K and images to higher resolution with the hollyw API. Use when the user wants a sharper or bigger video or image.
---

# Upscale with hollyw

- `upscale-video`: to `1080p` or `4k`, priced per second.
- `upscale-image`: priced per image.

Upload the file, create the job (input fields in the Inputs section of https://hollyw.app/developers), poll, download.

## Setup

1. Get an API key at https://hollyw.app/developers (API keys page of your hollyw.app account). Keys look like `hk_...`.
2. Export it: `export HOLLYW_KEY=hk_...`
3. Jobs are paid with hollyw credits (1 credit = $0.025). `GET https://api.hollyw.app/v1/models` (no key needed) lists every model, its inputs and its price in credits. Read it before you pick a model; models and prices change.

## How every job works

Everything is a job: create it, poll it, download the result.

```bash
# create
curl -s https://api.hollyw.app/v1/jobs -H "Authorization: Bearer $HOLLYW_KEY" -H "Content-Type: application/json" -d '<JSON>'
# -> {"id":"job_...","status":"queued","price":41}
# poll every 5 s until status is done or failed
curl -s https://api.hollyw.app/v1/jobs/<id> -H "Authorization: Bearer $HOLLYW_KEY"
# -> {"status":"done","outputs":[{"url":"https://..."}]}
curl -L -o out.<ext> "<outputs[0].url>"
```

Local files: upload first and use the returned url.

```bash
curl -s https://api.hollyw.app/v1/uploads -H "Authorization: Bearer $HOLLYW_KEY" -H "Content-Type: image/png" --data-binary @photo.png
# -> {"url":"https://hollyw.app/api/files/signed/..."}
```

Files over 100 MB: `POST /v1/upload-url` with `{"bytes": N}`, PUT the file to `put_url`, then use `url`.

Tell the user the job's `price` (credits) before creating anything long or high resolution. A failed job is refunded.

Full docs: https://hollyw.app/developers
