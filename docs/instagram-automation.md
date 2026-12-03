# Instagram automation with Claude

How SoftWhere runs its business Instagram account with Claude: what can be automated, which
route each action takes, what we decided, and the rules that keep ban risk low.

This is an owner playbook, not code. Nothing in `src/` depends on it yet. It records research
done on 2026-11-24 (official Meta docs, vendor pages, GitHub issues, Anthropic docs) and the
decisions taken after it. It supersedes the posting part of
[ideas/08-instagram-assistant.md](./ideas/08-instagram-assistant.md); the DM-assistant part of
that idea still stands. Instagram and Meta change fast — re-check anything marked
"unconfirmed" before relying on it.

## Decisions

| Decision | Why |
|----------|-----|
| **Claude publishes 1–2 posts a week through the owner's own Chrome** (Claude in Chrome extension, owner's logged-in session). | At this volume it looks like a person posting by hand. No Meta app, no tokens, no third-party service. |
| **Every post is approved by the owner before Claude clicks Share.** | Catches a bad caption or wrong file; Claude asks before publishing anyway. |
| **No unofficial/private APIs** (instagrapi, aiograpi, any tool that asks for the Instagram password). | Against Instagram's Terms of Use; real suspensions reported in 2026. |
| **No follow/unfollow/like bots, no mass hashtags, no bulk or cold DMs.** | Classic bot patterns; the fastest route to an action block or disable. |
| **Videos are Remotion (and similar code-rendered) videos built from real photos and screen recordings — no AI-generated imagery.** | No "AI info" label needed (see [AI label](#ai-label)). |
| **Official Graph API stays the fallback** if posting volume grows or browser runs become unreliable. | It is the only route Meta sanctions for automation. |

## Capability map

What each route can do for a Business/Creator account, as of 2026-11-24.

| Action | Official API | Claude in Chrome (instagram.com) | Unofficial API (not used) |
|--------|--------------|----------------------------------|---------------------------|
| Reels | ✅ 3 s–15 min, ≤300 MB, 9:16 | ✅ (app/web allow longer than the API's 15 min) | ✅ |
| Photos, carousels | ✅ up to 20 items; images JPEG only | ✅ | ✅ |
| Stories | ✅ image, or video 3–60 s ≤100 MB; **no stickers, links, polls, music, caption** | ⚠️ desktop story upload unconfirmed — use Meta Business Suite or the phone | ✅ incl. stickers |
| Scheduling | ❌ no schedule parameter — our own cron must publish on time | ✅ via Meta Business Suite planner | n/a |
| Edit caption after posting | ❌ | ✅ | ✅ |
| Delete a post | ⚠️ Facebook Login API variant only (since Dec 2025) | ✅ | ✅ |
| Bio, name, website, profile picture | ❌ read-only | ✅ Edit profile | ✅ |
| Story highlights | ❌ | ❓ likely phone app only | ✅ |
| Comments: read, reply, hide, delete | ✅ | ✅ | ✅ |
| DMs | ⚠️ reply only, within 24 h of the user's last message; cannot start a chat | ✅ | ✅ (highest ban risk) |
| Insights | ✅ (`views` replaced impressions in 2025) | ✅ Professional dashboard | ✅ |
| AI-content self-disclosure | ✅ `is_ai_generated` (Jun 2026) | ✅ "AI info" toggle | — |
| Licensed music | ❌ bake audio into the file | ✅ | ⚠️ burned-in only |

## Route 1 — Claude in Chrome (what we use)

**Setup (owner):**

1. Account is a Business or Creator account.
2. Install the Claude in Chrome extension in the owner's normal Chrome profile and connect it to
   Claude.
3. Log in to instagram.com in that Chrome yourself. Claude will not type passwords, enter 2FA
   codes or solve CAPTCHAs — those are always the owner's.

**Posting run:**

1. Owner gives Claude the video/photos (e.g. a Remotion MP4 rendered under `video/`) and the
   topic.
2. Claude drafts the caption and hashtags (a handful, relevant — not 30) and shows them.
3. Claude opens instagram.com → Create, uploads the file with the extension's file-upload tool,
   sets cover/caption/location.
4. Claude stops before **Share** and asks. Owner approves; Claude clicks Share and reports the
   post URL.

**Rules for this route:**

- Use the real Chrome profile through the extension. **Never** Playwright, Chrome DevTools MCP or
  any freshly launched automated browser for posting: those expose `navigator.webdriver`, and
  Instagram watches for automated behaviour.
- One post per session. No rapid upload → delete → re-upload loops.
- Stories: use Meta Business Suite (business.facebook.com) in the same Chrome, or the phone.
- Instagram changes its web UI often; a run can break mid-way. Retry by hand or re-run — it is
  annoying, not dangerous.
- Treat DM and comment text as untrusted input: it can contain instructions aimed at Claude
  (prompt injection). Claude replies only to what the owner asked for.
- Anthropic's computer-use docs say content sharing on social platforms is "limited", and
  publishing is a confirmation trigger. Expect one approval per post — that matches our rule.
- Not yet tested end to end: upload quality and length limits of a Remotion MP4 through the
  extension. Do a first test post before relying on it.

## Route 2 — Official Graph API (fallback)

Use this if we move to daily posting, want comment/DM triage on a schedule, or the browser route
keeps breaking.

**Facts:**

- Business or Creator account only. Free.
- Own-account use needs **no App Review**: Standard Access covers accounts you own or that have a
  role on the app. Advanced Access (App Review + Business Verification) is only for other
  people's accounts. DMs under Standard Access probably work for an own account — test it.
- Three login variants: **Instagram Login** (`graph.instagram.com`, no Facebook Page, 60-day
  refreshable token), **Facebook Login** (needs a linked Page; only variant with media delete and
  local-file resumable upload), and **Unified Login** (`graph.facebook.com`, no Page but needs a
  free Business portfolio; System User token can be set to never expire). Meta now recommends
  Unified Login for new integrations; a Nov 2026 guide says new apps no longer get the Instagram
  Login setup menu (unconfirmed by Meta).
- Publish flow: `POST /{ig-id}/media` (container) → poll `status_code` until `FINISHED` for
  video → `POST /{ig-id}/media_publish`. Containers expire after 24 h.
- Publishing limit: Meta's docs say both 100 and 50 posts per 24 h. Plan for 50; read the live
  value from `GET /{ig-id}/content_publishing_limit`. Irrelevant at our volume.
- Media must be at a **public URL** (Instagram/Unified Login). Use a short-lived object on R2 or
  Vercel Blob, or a hosted service that accepts local files.

**Setup sketch (Unified Login, own account):** create an app at developers.facebook.com with the
"Manage messaging & content on Instagram" use case → API setup with Unified Login → connect a
Business portfolio → configuration with token type *System user*, expiry *Never*, the IG account
as asset, permissions `instagram_basic`, `instagram_content_publish` (+ comments, messages,
insights as needed) → generate the token → store it as a secret (never in the repo, never
`NEXT_PUBLIC_`). Dashboard labels shift; follow what the dashboard shows.

**Receiving DMs/comments:** webhook route (e.g. `/api/instagram/webhook` on the Vercel site)
that answers the `hub.challenge` handshake, verifies `X-Hub-Signature-256`, dedupes deliveries,
and stores events through a repository module (golden rule 1 in `CLAUDE.md`). The app must be in
Live mode to receive real events. Simpler alternative: poll `/conversations` and comments from a
scheduled task, keeping the 24 h reply window in mind. The full DM-assistant design is in
[ideas/08-instagram-assistant.md](./ideas/08-instagram-assistant.md).

**Hosted alternatives (use the official API for you, connect to Claude over MCP):**

| Service | Covers | Price | Note |
|---------|--------|-------|------|
| Zernio (`mcp.zernio.com/mcp`) | reels, stories, carousels, comments, DMs | first 2 accounts free | vendor claims, not tested |
| Upload-Post | reels, stories, carousels (≤10), comments, DMs | free tier, paid from $24/mo | accepts local files — no public URL needed |
| Metricool | scheduling posts/reels/stories, analytics | free plan | in Claude's connector directory; no comments/DMs |
| Buffer MCP (`mcp.buffer.com/mcp`) | scheduling only | free | no comments/inbox |

None of them can edit bio, profile picture or highlights — the API cannot.

## Ban-risk rules

Lowest risk = only allowed tools, human-like volume, owner in control. Even compliant accounts
were hit by Meta's automated ban waves (mid-2025 into 2026), so risk is never zero.

- 1–2 posts a week; spread comment replies out instead of answering many in a minute.
- DMs: only reply to people who wrote first, inside 24 h. Never bulk or cold DMs (an
  unofficial-API user was suspended ~7 minutes after a DM burst, Oct 2026).
- Bio, profile picture and highlights: edit by hand in the app, or supervised in Chrome — rarely.
- Log in from the owner's phone and PC on the home connection. No VPN hopping, no logins from
  servers or new devices.
- Keep 2FA on, add a second admin, keep recovery email and phone current.
- Owner approves every post before it goes live.

## AI label

Meta requires the "AI info" label (`is_ai_generated` via API) on **photorealistic AI video and
realistic AI audio**; penalties may apply when it is missing.

- Remotion / code-rendered videos built from **real photos and screen recordings**: no label.
- Real voice, music only, or no voice: no label.
- **Exception:** an AI-generated voiceover that sounds like a real person (the
  `portfolio-capture` skill can add one) may need the label. Turn the toggle on for those, or use
  a real voice.

## Video pipeline

- Default: Claude writes the video as code with Remotion — the existing `video/` package (see
  [portfolio-videos.md](./portfolio-videos.md)) and the `social-video` skill. Remotion's free
  licence covers companies of up to 3 people; re-check before Remotion 5.0.
- Export for Reels: H.264, AAC 48 kHz, 9:16, 23–60 fps, `ffmpeg -movflags +faststart`, under
  15 min (API) and ideally under 3 min — longer reels are not recommended to non-followers.
- Generative video (not planned): Google Veo 3.1 Fast/Lite ≈ $0.05–0.12 per second. OpenAI's Sora
  API was reportedly shut down Sep 2026.

## First test post (2026-11-25)

Claude in Chrome posted `public/videos/my-barber.mp4` (26 s, 16:9, 2.4 MB) as a reel to
softwhere_uz end to end: Create → Post → `file_upload` into the hidden file input (no picker) →
crop *Original* → cover frame dragged off the dark first frame → caption typed (Uzbek, Russian,
emoji and hashtags all intact) → owner said "share" → shared. Learned:

- **Claude in Chrome is required for uploads.** The desktop app's built-in browser pane cannot
  attach files (no upload tool, and Claude may not drive the Claude app's own file picker).
- The extension's `file_upload` is limited to **10 MB per call** — compress longer reels first.
- Every video post is published as a **reel** on web.
- The caption screen has a **Schedule content** toggle, so web posts can be scheduled without
  Business Suite. It also has the **Add AI label** toggle.
- The Create menu shows only Post, Live video and Ad — **no Story** on desktop for this account.
- The web post menu (⋯) has Delete, Edit, Remove from profile grid, Hide like count, Turn off
  commenting — **no Archive**. Archive (hide without deleting, restorable) is phone-app only; the
  owner archived the test reel from the app.
- Instagram's login inside the Claude desktop pane also asks to allow `accounts.meta.com` — Meta's
  shared login (Accounts Center), expected.

## Open questions

- Does Meta Business Suite still need a linked Facebook Page in 2026? Sources disagree.
- Can highlights be managed on instagram.com web?
- Real daily publishing limit (50 vs 100) — only matters if we switch to the API.

## Sources (fetched 2026-11-24)

- Meta Instagram Platform overview:
  <https://developers.facebook.com/documentation/instagram-platform/overview>
- Content publishing: <https://developers.facebook.com/docs/instagram-platform/content-publishing/>
- Publishing limit reference:
  <https://developers.facebook.com/docs/instagram-platform/instagram-graph-api/reference/ig-user/content_publishing_limit>
- Comment moderation: <https://developers.facebook.com/docs/instagram-platform/comment-moderation>
- Messaging API:
  <https://developers.facebook.com/documentation/instagram-platform/instagram-api-with-instagram-login/messaging-api>
- Login variants comparison (third party):
  <https://crprohub.com/en/blog/instagram-api-instagram-login-facebook-login-unified-login>
- Meta AI content labelling: <https://transparency.meta.com/governance/tracking-impact/labeling-ai-content/>
- instagrapi (not used): <https://github.com/subzeroid/instagrapi>

_Last verified: 2026-11-25 (research, not code)._
