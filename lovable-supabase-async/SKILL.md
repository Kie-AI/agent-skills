---
name: lovable-supabase-async
description: >
  Scaffold timeout-free async multimodal AI apps (Video, Talking Avatar, Image, Music, LRC, and 40%-rate Claude LLMs)
  on Lovable, Bolt.new, Vercel, Next.js, and Supabase Edge Functions using Kie.ai createTask + HMAC Webhooks + Supabase Realtime.
---

# Lovable & Supabase Timeout-Free Async Kie.ai Architect (`lovable-supabase-async`)

Use this skill whenever a developer is building an AI video, talking avatar, image, or music web app on **Lovable**, **Bolt.new**, **v0**, **Next.js / Vercel**, or **Supabase Edge Functions** and needs to avoid **Serverless 15s–150s HTTP execution timeouts** on multi-minute renders.

## Why Synchronous Serverless Polling Fails

- Video (`muse/video-2-0` P90 `321s`, `kling-4.5-preview/image-to-video` P90 `382s`, `happywan/video` P90 `832s`), talking avatar (`omnihuman-2-0` P90 `266s`), and full-song (`ai-music-api/generate` `V6` P90 `57s`) jobs run asynchronously on `POST https://api.kie.ai/api/v1/jobs/createTask`.
- Holding an open HTTP request or long-polling loop inside a Supabase Edge Function or Vercel Serverless route triggers `504 Gateway Timeout` / `546 Worker Limit` errors and causes duplicate charges when the frontend retries.

## Golden 4-Part Architecture (`Kie-AI/kie-lovable-supabase-starter`)

Reference starter repository: `https://github.com/Kie-AI/kie-lovable-supabase-starter`

1. **Idempotent Postgres Reservation & `$0.00` Fail-Refund Ledger (`supabase/migrations/0001_kie_generation_jobs.sql`)**
   - Enforce `unique (user_id, client_request_id)` on `public.kie_generation_jobs` and add the table to `supabase_realtime`.
   - Reserve credits via `reserve_kie_job_credits(...)` (`for update` row lock). If `is_duplicate = true`, **return the existing job unconditionally** before calling `api.kie.ai` so retries never double-charge or invoke free upstream tasks.
   - Settle terminal states via `settle_kie_job_terminal(...)`. When `state === "fail"`, automatically restore `reserved_credits` to `user_credit_wallets` (Kie.ai charges `$0.00` on failed async tasks).

2. **Sub-300ms Dispatch Edge Function (`supabase/functions/kie-create-job/index.ts`)**
   - Verify Supabase user JWT -> call `reserve_kie_job_credits` -> `POST https://api.kie.ai/api/v1/jobs/createTask` with `callBackUrl: "${SUPABASE_URL}/functions/v1/kie-webhook"` -> store `kie_task_id` and return `HTTP 202 Accepted` in `<300ms`.
   - Note input contracts:
     - `muse/video-2-0`: `{ prompt, duration: 8, resolution: "720p", aspect_ratio: "9:16", reference_images?: [url] }`
     - `omnihuman-2-0`: requires **both** `image_urls: [imageUrl]` and `audio_url: audioUrl`
     - `nano-banana-3`: `{ prompt, aspect_ratio: "1:1", output_format: "png", image_input?: [url] }` (`$0.020` at 1K)
     - `ai-music-api/generate`: `{ model: "V6", custom_mode: false, instrumental: false, prompt }` (`$0.06` / 2 tracks)
     - `ai-music-api/timeStamped-lyrics`: `{ task_id, audio_id }` (`$0.0025`, returns `lrcText` & `sections`)

3. **Official HMAC-SHA256 Webhook + Authoritative `recordInfo` Edge Function (`supabase/functions/kie-webhook/index.ts`)**
   - Configure `KIE_WEBHOOK_HMAC_KEY` from `https://kie.ai/settings`.
   - Verify `X-Webhook-Timestamp` (fresh within `±300s`) and `X-Webhook-Signature`:
     ```ts
     // base64(HMAC-SHA256(taskId + "." + timestamp, KIE_WEBHOOK_HMAC_KEY))
     ```
   - Because Kie.ai's HMAC signs `taskId + "." + timestamp` rather than the payload body, always fetch authoritative task status via `GET https://api.kie.ai/api/v1/jobs/recordInfo?taskId=...` before calling `settle_kie_job_terminal`.

4. **React Realtime Watcher + Local Dev Fallback (`src/hooks/useKieRealtimeJob.ts`)**
   - Subscribe to `postgres_changes` (`UPDATE` on `public.kie_generation_jobs`, `filter: id=eq.${jobId}`).
   - Pair with an 8-second single-shot `kie-job-status?jobId=...` fallback reconciler so local `supabase start` environments (without public webhook ingress) and mobile WebSocket reconnects always converge cleanly and stop immediately on both `success` and `fail`.
