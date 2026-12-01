---
name: hollyw-swap
description: Swap a whole character into an existing video with the hollyw API (the person in the clip becomes the one in your photo). Use for AI video trends, character replacement or starring yourself in a clip.
---

# Swap a character into a video with hollyw

The `swap` job replaces the whole character in a video with the person from a photo (not just the face). It is priced per second of video (see `/v1/models`).

1. Upload the source video and the photo.
2. Create a `swap` job with them; the exact input field names are in the Inputs section of https://hollyw.app/developers.
3. Poll and download.

Only use photos of people who agreed to it.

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
