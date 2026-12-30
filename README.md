# Kie.ai Official Agent Skills (`SKILL.md`)

Official [Agent Skills](https://agentskills.io) for discovering, pricing, and calling 200+ multimodal AI models on [Kie.ai](https://kie.ai) and configuring local coding agents (Claude Code, Codex CLI, Cursor, Windsurf, Grok Build).

## One-Line Installation

```bash
npx skills add Kie-AI/agent-skills
```

Or install directly from the Kie.ai edge discovery endpoint:

```bash
npx skills add https://kie.ai
```

## Included Skills

| Skill | Path | Purpose |
|---|---|---|
| **`kie-models`** | [`kie-models/SKILL.md`](./kie-models/SKILL.md) | Discover live models (`GET /api/v1/models`), inspect exact OpenAPI parameter schemas, check catalog pricing & 24h rolling success rates, and run image, video, Suno music, and speech tasks via `curl` or bundled `scripts/kie-cli.mjs` |
| **`kie-chat-agents`** | [`kie-chat-agents/SKILL.md`](./kie-chat-agents/SKILL.md) | Configure **Codex CLI** (`/openai/v1`), **Claude Code** (`/anthropic`), and **Grok Build** against Kie.ai's native wire protocols, including local protocol-translation proxy recipes |
| **`lovable-supabase-async`** | [`lovable-supabase-async/SKILL.md`](./lovable-supabase-async/SKILL.md) | Scaffold timeout-free async multimodal apps on Lovable, Bolt.new, Vercel & Supabase Edge Functions (`202 Accepted` dispatch + `X-Webhook-Signature` HMAC-SHA256 + `supabase_realtime` + automatic `$0.00` failed-task credit refund) — full starter at [Kie-AI/kie-lovable-supabase-starter](https://github.com/Kie-AI/kie-lovable-supabase-starter) |
| **`telegram-miniapp-ai-bot`** | [`telegram-miniapp-ai-bot/SKILL.md`](./telegram-miniapp-ai-bot/SKILL.md) | Build commercial Telegram Bots & Mini Apps with `WebAppData` HMAC auth, Telegram Stars (`XTR`) credit ledgers, async `createTask` webhooks, and automatic `$0.00` failed-task refunds — full starter at [Kie-AI/kie-telegram-miniapp-starter](https://github.com/Kie-AI/kie-telegram-miniapp-starter) |
| **`dtc-ad-factory`** | [`dtc-ad-factory/SKILL.md`](./dtc-ad-factory/SKILL.md) | Batch-produce 9:16 TikTok & Meta Reels AI UGC video ads with label-locked SKU first frames (`nano-banana-3`), natural UGC voiceovers (`google/gemini-3-8-flash-tts`), lip-synced 9:16 renders (`muse/video-2-0` / `omnihuman-2-0` / `happywan/video`), and royalty-free BGM (`ai-music-api/generate`) — full CLI & n8n kit at [Kie-AI/kie-dtc-ad-skill](https://github.com/Kie-AI/kie-dtc-ad-skill) |

Chinese documentation is available under `references/zh-CN.md` inside each skill directory.

## License

MIT — see [LICENSE](./LICENSE).
