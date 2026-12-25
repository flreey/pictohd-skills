# PicToHD n8n Zero-Dependency Template

Import `pictohd-upscale-transparent-png.workflow.json` directly into any n8n Cloud or self-hosted instance — no community nodes required.

## Setup (2 Minutes)

1. Create an API key (`pic_live_...`) at [pictohd.com/app/api-keys](https://pictohd.com/app/api-keys).
2. Buy a one-time credit pack at [pictohd.com/pricing?via=n8n](https://pictohd.com/pricing?via=n8n) (1 credit per started 4 MP upscale; 20 credits face rebuild; 25 credits old photo restore).
3. In n8n, create a **Header Auth** credential named `PicToHD API Key`:
   - **Name**: `Authorization`
   - **Value**: `Bearer pic_live_YOUR_API_KEY`
4. Import `pictohd-upscale-transparent-png.workflow.json`, select your `PicToHD API Key` credential on both HTTP Request nodes, set `image_url` (or switch to binary `multipart/form-data` upload), and run.

## How It Works

- `POST https://pictohd.com/api/v1/upscale?via=n8n` automatically preserves transparent PNG alpha channels on the server without white or black halos and waits up to 18 seconds for fast jobs to finish in one request.
- If a 4K/8K or two-stage restoration job takes longer than 18 seconds, PicToHD returns HTTP `202` with `job_id`, and the built-in `IF -> Wait 3s -> Poll` loop completes automatically before downloading the binary PNG.
