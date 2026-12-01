---
name: hollyw-video
description: Generate AI videos from a text prompt or reference images with the hollyw API (Seedance, MAGI-2, Wan, MiniMax). Use when the user asks to make, generate or animate a video clip.
---

# Generate a video with hollyw

Video models: `seedance-2.5`, `magi-2` (1080p, 30 s), `wan-3.0`, `minimax-h3`. Check `/v1/models` for each one's allowed `seconds`, `aspect`, `resolution` and how many `image_urls` / `audio_urls` / `video_urls` it takes.

Job body:

```json
{"model":"seedance-2.5","input":{"prompt":"a red fox running through snow","seconds":5,"aspect":"9:16","resolution":"720p"}}
```

Image-to-video: add `"image_urls": ["<uploaded url>"]`. Vertical shorts: `"aspect": "9:16"`.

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
