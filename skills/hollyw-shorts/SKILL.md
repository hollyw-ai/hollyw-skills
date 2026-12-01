---
name: hollyw-shorts
description: Cut a long video or a YouTube link into vertical short clips with captions using hollyw OpenShorts. Use when the user wants shorts, reels or TikToks from a podcast, stream or long video.
---

# Turn a long video into shorts with hollyw OpenShorts

1. Get the source in: upload the file (`/v1/uploads` or `/v1/upload-url`), or import a YouTube video with the free `import-youtube` job.
2. Create an `openshorts` job on that video. It is priced per minute of source video (see `/v1/models`).
3. Poll the job; `outputs` holds the vertical clips with captions.

Read the Inputs section of https://hollyw.app/developers for the exact input fields of `import-youtube` and `openshorts`.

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
