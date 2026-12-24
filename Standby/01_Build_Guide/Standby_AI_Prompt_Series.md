# Standby — AI Prompt Series (P0–P7)

Copy-paste prompts for building Standby with an AI coding assistant, from empty repo to launch.
Companion to the **Standby Build Guide & Work Plan** document. Each prompt is self-contained: paste it as-is, in order, one per phase.

> **How to use**
>
> 1. Run the prompts **in order** (P0 → P7) — each one assumes the previous phase's code exists.
> 2. Give the model your real values when it asks (bot token stays a placeholder everywhere; never paste real tokens into chat).
> 3. After each prompt: run its manual test checklist **before** moving on. A phase that isn't tested isn't done.
> 4. When a prompt's output has bugs, reply with the exact error + the file + what you expected — do not re-paste the whole prompt.

---

# P0 — Project Scaffold & Wrangler Config

**When to run:** Day 1 — before any code exists  
**Model hint:** Any strong coding model (Claude, GPT-4-class, Gemini); use an agent/Claude Code-style workflow if available.

**Why this prompt exists:** Turns an empty folder into a valid Cloudflare Workers project with every binding the stack needs (D1, KV, DO, static assets, routes). Doing this first means every later prompt lands in a repo that already runs.

## P0 Prompt (paste verbatim)

```
You are a senior Cloudflare Workers engineer. Scaffold a production project called "standby" with the following exact requirements:

CONTEXT
- Product: Standby — a website chat widget whose messages forward to the site owner's Telegram, and owner replies route back to the visitor's widget.
- Runtime: Cloudflare Workers (free tier), TypeScript, one Worker with four route groups: /api/chat, /api/telegram-webhook, /admin/*, /widget/*.
- Storage: D1 (primary DB), Workers KV (cache/counters), one Durable Object class (SessionRoom) with SQLite backend, Workers Static Assets for /widget/*.
- The owner's own domain will serve this via a Worker Route (chat.example.com pattern).

DELIVERABLES
1. wrangler.toml (or wrangler.jsonc) with: name, main, compatibility_date, [vars] placeholders, d1_databases binding (DB, database_name standby-db, migrations dir), kv_namespaces binding (CACHE), durable_objects binding, [[migrations]] for the DO class, [assets] for ./public with "not_found_handling" notes, and routes commented out until deploy.
2. package.json with wrangler, typescript, vitest, @cloudflare/workers-types as devDependencies.
3. src/index.ts exporting a fetch() handler that routes by pathname to placeholder handlers, each returning 501 with a TODO comment.
4. migrations/0001_init.sql creating tables: sites(id, owner_chat_id, site_key, domain, created_at), site_configs(site_id, greeting, color, position, offline_hours, is_active), sessions(id, site_id, visitor_name, page_url, last_message_at, created_at), chat_messages(id, session_id, role enum('visitor','owner','system'), text, telegram_message_id, created_at), admin_users(id, telegram_user_id, is_owner). Include indexes on chat_messages(session_id, created_at), sessions(site_id, last_message_at) and a UNIQUE constraint on telegram_message_id.
5. A minimal vitest setup with one smoke test that asserts the router returns 501 for unknown routes (use @cloudflare/vitest-pool-workers if available).

CONSTRAINTS
- Free-tier friendly: no paid bindings, no Queues, no R2.
- Everything typed; no "any" without a comment justifying it.
- Output full file contents, no ellipses, no "rest stays the same".

Print the files in this order: wrangler.toml, package.json, src/index.ts, migrations/0001_init.sql, src/router.test.ts. After the files, list the exact wrangler commands (create D1, create KV, apply migration, dev) in a numbered "First Run" checklist.
```

**Expected output:** A repo where `npx wrangler dev` boots, the router 501s every route, and `wrangler d1 migrations apply` creates the schema. Later prompts replace the 501 handlers one by one.

**Next:** Run P1 next; it fills /api/telegram-webhook and the sendMessage helper.

---

# P1 — Telegram Spine — Webhook + sendMessage + Reply Router

**When to run:** Days 4–10 — the heart of the product, built before any UI  
**Model hint:** Your strongest coding model. This is the highest-risk code in the product; review line by line.

**Why this prompt exists:** Implements the three Telegram primitives every message flows through: verifying Telegram's webhook (secret_token header), sending owner notifications (sendMessage), and — the piece most DIY bots get wrong — mapping the owner's Telegram reply back to the exact visitor session via reply_to_message. Build and test this with curl + the Telegram app alone; no widget needed yet.

## P1 Prompt (paste verbatim)

```
You are implementing the Telegram core of Standby, a Workers-based chat-to-Telegram bridge. The scaffold already exists (Hono-style fetch handler, D1 binding DB, migrations applied). Now implement, in TypeScript:

1. src/lib/telegram.ts — a typed Bot API client with exactly these functions:
   - callBotApi<T>(method, token, payload): fetch https://api.telegram.org/bot<token>/<method>, JSON in/out, retry once on 429 honoring retry_after, never throw on 4xx — return { ok, result, error }.
   - sendOwnerNotification(token, chatId, sessionHeader, text): sendMessage with parse_mode "HTML", a <b>session header</b> line (visitor name, page, time) above the text, disable_web_page_preview true.
   - setWebhookWithSecret(token, url): setWebhook with a generated secret_token (32+ chars, [A-Za-z0-9_-]), drop_pending_updates true, allowed_updates ["message"].
2. src/handlers/telegramWebhook.ts — POST /api/telegram-webhook:
   - Reject unless header X-Telegram-Bot-Api-Secret-Token matches the site's stored secret (per-site, looked up by which bot received the update — parse update.message.from/ chat to find the site by owner_chat_id or bot token mapping; support a sites_by_token lookup table if needed).
   - Handle /start: save owner's chat_id + their Telegram user id into sites/admin_users, reply with a short confirmation text.
   - Handle a normal text message that IS a reply (message.reply_to_message present): find the chat_messages row whose telegram_message_id equals reply_to_message.message_id → load its session → store the owner's reply in chat_messages → return { sessionId, text } so the DO layer (later prompt) can push it to the widget.
   - Handle a NON-reply message from the owner: reply in Telegram with a friendly rule reminder: "Reply under a customer's message so Standby knows where to send it." Never broadcast.
   - Always return 200 to Telegram (even on handled errors) and log via console.log for Workers tail, because Telegram retries non-2xx aggressively.
3. src/handlers/sendToTelegram.ts — POST /api/chat step 2: after storing the visitor message, call sendOwnerNotification, persist the returned message id into chat_messages.telegram_message_id. This id is the routing anchor.

HARD REQUIREMENTS
- All Telegram calls go through callBotApi; no direct fetch calls to api.telegram.org elsewhere.
- Per-chat send discipline: at most 1 message/second per chat — implement a tiny in-memory lastSentAt guard per chatId within the isolate (document that exact rate safety is later moved to a DO counter).
- JSON payload size: truncate visitor text to 3,500 chars for Telegram, keep the full text in D1, and note "(truncated)" in the notification.
- TypeScript strict; every handler is a pure function of (request, env) for testability.

Output: full contents of the three files plus a short curl script that (a) sets a webhook against wrangler dev's URL using a real token placeholder, (b) simulates a webhook POST with a fake update JSON, and (c) prints what a correct 200 response looks like. Then list five manual test cases with expected Telegram behavior (start flow, visitor message, owner reply, owner non-reply, tampered secret).
```

**Expected output:** You can paste a fake update JSON with curl and watch the right thing happen in Telegram. End-to-end: visitor message (curl) → owner notification in Telegram; owner replies in Telegram → row appears in chat_messages with role='owner'.

**Next:** P2 adds the actual widget (loader + iframe) that feeds this spine.

---

# P2 — Web Widget — Loader, iframe, Chat UI

**When to run:** Days 11–18 — only after P1 works end-to-end  
**Model hint:** Any strong coding model; specify Preact to keep the bundle ~40 KB, or Svelte 5 if you prefer.

**Why this prompt exists:** Builds the visitor-facing surface: a one-line embed script, a floating button, and a chat window that talks to /api/chat and restores history from a localStorage session_id. The widget is the only part visitors ever see, so it gets the polish budget — but it contains no business logic; it is a face over the P1 spine.

## P2 Prompt (paste verbatim)

```
Build the Standby web widget for Cloudflare Workers Static Assets. Stack: Preact (or Svelte 5) + plain CSS, no CSS framework, no icon library (inline SVG only). Total iframe bundle budget: ≤ 45 KB gzipped.

FILES
1. public/widget.js — the one-line loader (~2 KB). Reads window.STANDBY = { siteKey: "...", baseUrl: "https://chat.standby.im" }. Injects a floating button (bottom-right default, configurable position). First click lazy-mounts an <iframe src="{baseUrl}/widget/index.html?site_key=...&referrer=..."> in a rounded container; remembers "opened" state in sessionStorage. PostMessage relay: forwards messages between iframe and host page so the iframe never needs cross-origin cookies.
2. public/index.html + public/widget/* — the iframe app:
   - Header bar: site greeting (fetched from /api/chat bootstrap), minimize button.
   - Message list: bubbles, timestamps, auto-scroll on new message, "restore" state if no messages.
   - Composer: text input (maxlength 2000), send button, Enter to send / Shift+Enter newline.
   - Optional name capture: first message asks the name inline (a small "What's your name?" chip) unless config.greeting says skip.
   - Polling client (replace later with WebSocket): GET /api/chat/poll?session_id=...&after=<last_id> every 5 s while visible, backoff to 30 s when document.hidden; immediate poll after sending.
   - localStorage: standby_session_id per siteKey (namespaced key so one domain can host multiple widgets in testing).
   - Accessibility: focus trap inside the widget when open, Esc closes, aria-live="polite" on the message list, and the button is a real <button aria-label="Open chat">.
3. src/handlers/chatApi.ts — the server side:
   - GET /api/chat/bootstrap?site_key → { greeting, color, position, session_id (new or existing), history: [...] } (history: last 50 messages for that session).
   - POST /api/chat { site_key, session_id, name?, text, page_url } → validate site key, upsert session, insert chat_messages row (role visitor), call the P1 sendToTelegram handler, return { ok, message_id, created_at }.
   - GET /api/chat/poll?session_id&after → JSON list of newer messages (owner + system), capped at 50.
   - Rate limit: per session_id max 10 messages/minute and per IP max 30/minute — enforce with the Durable Object counter pattern (or KV with short TTL as a stopgap, noting the 1,000-writes/day cap).

CONSTRAINTS
- Zero third-party requests from the iframe: fonts are system stack, no analytics, no external images.
- CSP-friendly: no inline scripts except the tiny bootstrap in index.html if unavoidable (justify it).
- The iframe must look good at 320 px wide and at 480 px.

Output full file contents, then a manual QA checklist of 10 items (lazy load, focus trap, history restore, backoff, etc.) and the exact curl commands for bootstrap/send/poll.
```

**Expected output:** A one-line <script> on any static site opens a working chat; messages typed in the browser appear in the owner's Telegram (via P1), and owner replies appear in the widget within one poll cycle.

**Next:** P3 upgrades delivery from polling to Durable Object WebSockets with hibernation.

---

# P3 — Real-Time Push — Durable Object WebSockets (Hibernation)

**When to run:** Days 28–35 — after core flows are stable; before public launch  
**Model hint:** Coding model with Workers + DO familiarity. Hibernation API specifics matter here.

**Why this prompt exists:** Replaces 5-second polling with instant push. One Durable Object per session holds the open WebSocket and 'hibernates' between events, so wall-clock time isn't billed — the only free-tier-safe way to hold sockets open. Also becomes the authoritative rate-limit counter, relieving KV's 1,000-writes/day cap.

## P3 Prompt (paste verbatim)

```
Add real-time delivery to Standby using a Durable Object (class SessionRoom, SQLite backend, WebSocket hibernation) on the Workers free tier.

ARCHITECTURE CONTRACT
- One SessionRoom instance per chat session, idFromName(session_id).
- The widget connects via WebSocket to /api/ws?session_id=...&site_key=... (the Worker upgrades and forwards into the DO).
- When an owner reply lands (from the P1 webhook), the Worker calls the DO's pushOwnerMessage(text) method; the DO writes it to its own SQLite store AND forwards to any attached socket, then hibernates.
- The DO tracks: lastEventId (monotonic), connectedSocketCount, and rate-limit counters {sessionMsgTimes: number[], ipCounts: Record<string, number[]>}.

IMPLEMENT
1. src/do/sessionRoom.ts — full DO class:
   - fetch(): WebSocket upgrade with acceptWebSocket() (hibernation API), tags each socket with the session id, replies to a "ping" text frame with "pong" (client keeps alive every 30 s).
   - pushOwnerMessage(text, messageId): stores the event, uses this.ctx.broadcastToSockets? — NO: iterate this.ctx.getWebSockets() and send JSON {type:"owner_message", text, message_id}; if zero sockets, just store (poll fallback remains).
   - rateLimit(key, limit, windowMs): sliding window from the stored arrays, returns allow/deny + retryAfter.
   - hibernation-safe: NO in-memory Map<WebSocket,...> that assumes the isolate stays alive; everything durable goes to this.ctx.storage.sql or env.DB.
2. src/handlers/wsUpgrade.ts — validate site_key + session before upgrading; attach the socket with a tag so getWebSockets(tag) targets only this session's sockets.
3. Wire P1's reply router: instead of (or in addition to) writing owner messages straight to D1, call the DO; the DO remains the single writer for its session's event log (sync to D1 in the same call for the history browser).
4. Update the widget's transport: try WebSocket first, fall back to the P2 poll loop if the socket errors twice in a row; show a subtle "reconnecting" state; on reconnect, fetch missed events via the poll endpoint (after=lastEventId).

REQUIREMENTS
- Free-tier math in comments: why hibernation keeps duration-based billing at ~0 (13,000 GB-s/day allowance) even with 100 concurrent open sockets.
- Test: vitest-pool-workers DO test that opens a socket via a helper worker, pushes a message, and asserts the client received the frame.
- Handle the "socket open across deploy" case: client must reattach transparently.

Output the full DO class, the upgrade handler, the widget transport diff, and the vitest file. Then a paragraph: what changes in the free-tier capacity math now that sockets are held open (requests/day are unchanged; explain).
```

**Expected output:** Owner replies appear in the open widget in under a second, without polling. With no traffic, the DO hibernates and costs nothing; rate limits now live in the DO instead of KV.

**Next:** P4 wraps the whole thing in the owner dashboard (setup wizard, customizer, history).

---

# P4 — Admin Dashboard — Setup Wizard & Widget Customizer

**When to run:** Days 19–27 (in parallel with P3 is fine)  
**Model hint:** Any strong coding model; this is standard CRUD + forms over Workers.

**Why this prompt exists:** Turns the project from a developer script into a product: the owner's first-run wizard (paste bot token → webhook registered automatically → test message proves it works), the widget customizer, the Customers view, and the conversation history browser — the complete dashboard.standby.im experience. This is where the '60-second install' promise is actually delivered.

## P4 Prompt (paste verbatim)

```
Build the Standby owner dashboard (served at dashboard.standby.im) as Static Assets + API routes inside the same Worker (no separate frontend deploy). Vanilla Preact again, one-page app, hash routing (#/wizard, #/sites, #/site/<id>, #/customers, #/history/<session>).

PAGES & FLOWS
1. #/wizard — three steps, resilient to re-entry:
   a. Paste bot token (format check, never stored client-side in localStorage; stored server-side in D1 or as an encrypted var).
   b. The Worker calls setWebhookWithSecret (P1) against chat.standby.im, saves secret_token, then calls sendMessage with a test message to the owner — but the owner's chat_id is unknown until they press /start. So step b shows: "Open Telegram and press Start on your bot, then click 'I've pressed Start'." On click, the Worker getUpdates once (webhook briefly off — or use the /start handler writing owner_chat_id, then poll the sites table for up to 30 s server-side via a fetch loop? NO — design it properly: the /start webhook handler flips sites.owner_chat_id; the dashboard page polls GET /api/wizard/status?site_id= every 2 s until it flips). Show a success banner with the bot's deep-link t.me/<bot> as a clickable link.
   c. Site registration: domain (optional), greeting text, brand color (color picker with 6 presets + custom), widget position, offline hours (default "always online"). On save, generate site_key (26-char URL-safe) and show the embed snippet with a Copy button — the snippet is exactly:
      <script>window.STANDBY={siteKey:"...",baseUrl:"https://chat.standby.im"};</script>
      <script src="https://chat.standby.im/widget.js" defer></script>
2. #/sites — cards per site: active toggle, message counts (last 7 days from D1), quick links.
3. #/site/<id> — customizer with LIVE PREVIEW: an iframe of the actual widget pointed at this site's config; changes save on blur and hot-reload the preview iframe.
4. #/customers — the customer list: one row per visitor (aggregated over all their sessions for this site): display name (or "Visitor" if unnamed), first seen, last active, total messages, last page they chatted from, and a status chip (Active / Replied / Waiting). Name search box (SQL LIKE over display_name), site filter dropdown, "Export CSV" button (streams a CSV via a Worker response, no client-side blob building), and clicking a row opens #/history/<session> for their latest session. Query shape: sessions LEFT JOIN chat_messages aggregated per visitor key (session_id's visitor identity = name + localStorage id; group by the stable visitor_id you add to the sessions table in a small migration 0002_visitors.sql, which also backfills visitor_id = session id for existing rows).
5. #/history/<session> — full transcript (both roles), visitor metadata (first seen, pages visited if captured), and a "reply from dashboard" box that calls the same code path as the Telegram reply router (so dashboard replies are first-class).

API CONTRACT (all under /admin/api/*, session via a short-lived signed cookie issued by a magic-link flow: owner enters their Telegram handle in the login box, the bot sends them a one-time link)
- POST /admin/api/login {telegram_handle} → sends magic link via bot DM
- GET /admin/api/session, POST /admin/api/logout
- CRUD: /admin/api/sites, /admin/api/sites/:id, /admin/api/sites/:id/config
- GET /admin/api/customers?site_id&q=&page= → paginated customer rows (visitor_id, name, first_seen, last_active, msg_count, last_page, status)
- GET /admin/api/customers/:visitor_id/sessions → that visitor's session list
- GET /admin/api/sessions?site_id&page=, GET /admin/api/sessions/:id/messages
- GET /admin/api/customers.csv?site_id → CSV stream with the same columns as the list

SECURITY
- All /admin/api routes verify the signed cookie (HMAC via Web Crypto, secret from env) AND owner-scope every query by site ownership (cookie's telegram_user_id → sites.owner_chat_id) — never trust a site_id from the client alone.
- The bot token is never returned by any GET; a redacted preview only (first 6 + last 4 chars).

Output full source (files list first), the magic-link auth flow as a numbered sequence, migration 0002_visitors.sql, and a 12-item manual QA checklist covering wizard re-entry, token paste errors, preview hot-reload, customer search/filter/CSV, cross-owner site access attempts (must 404), and session expiry.
```

**Expected output:** A non-developer owner can go from zero to an embeddable snippet in under five minutes without touching wrangler, browse every customer with history and status in one screen, and answer chats either in Telegram or the dashboard.

**Next:** P5 hardens everything: spam, limits, secrets, observability.

---

# P5 — Hardening — Spam, Secrets, Limits, Observability

**When to run:** Days 28–35 — gate for public launch  
**Model hint:** Coding model; also run this as a review prompt against existing code (it doubles as a security checklist).

**Why this prompt exists:** A chat form that accepts text from anonymous visitors is an abuse magnet. This prompt implements layered spam defense, secret hygiene, and the minimal observability you can afford on the free tier (no Logpush) — plus the specific upgrades for when usage outgrows the free plan.

## P5 Prompt (paste verbatim)

```
Harden Standby (Workers + D1 + DO + widget) for public launch. Audit and then implement, in TypeScript:

1. ABUSE LAYER (ordered, cheapest first):
   - Honeypot: hidden form field in the widget (name="website") — any value = reject with a normal-looking response (HTTP 200, { ok: true } but store nothing) to not tip off bots.
   - Limits (all in the SessionRoom DO, sliding window): visitor 10 msgs/min, 100/hour, 1000/day; per-IP 30/min aggregated across sessions for that site (DO can't see global IP cheaply — state the design honestly: per-session in DO, per-IP in a shared "IpGuard" DO, idFromName(site_id + ip_hash), with ip_hash = SHA-256 first 16 hex chars, no raw IP ever stored).
   - Message filters: strip zero-width characters, collapse 5+ line breaks, reject messages > 2,000 chars client-side and > 3,500 server-side, and a tiny profanity/spam word list per site (owner-editable, default empty — privacy stance).
   - Cooldown on new sessions: a brand-new session may send max 3 messages in its first 30 seconds.
2. SECRET HYGIENE:
   - Bot tokens stored only in D1; add a small envelope-encryption layer: encrypt tokens at rest with AES-GCM using a key derived from env.MASTER_SECRET (a Wrangler secret), never log plaintext, and show a redacted preview in the dashboard.
   - Rotate webhook secret_token on owner request ("Reset connection" button) and re-register the webhook in one action.
3. FAILURE BEHAVIOR:
   - Telegram API down or 5xx: enqueue the visitor message into a d1 outbox table (pending_notifications) and retry via a scheduled cron handler every minute for up to 24 h (capped 10k messages — remember free Queues aren't used at all; this is a D1 mini-outbox).
   - Widget sees a 429: show "You're sending fast — take a breath" inline, and disable the composer for retryAfter seconds.
4. OBSERVABILITY (free-tier legal):
   - A structured console.log line per request: {route, site_id, ms, status} — readable with "wrangler tail".
   - A tiny GET /api/health returning {ok, db: true/false, ts} for an uptime checker (e.g., a free external monitor hitting it daily — also keeps a cold-start from ever being the visitor's first hit).
   - Optional Workers Analytics Engine if the account has it; otherwise count messages per site in D1 (a message_stats table with counters, updated by one UPDATE per message — batched by the cron from the outbox pattern above).
5. MULTI-TENANT ISOLATION (for the hosted posture on dashboard.standby.im):
   - Every admin API handler must owner-scope: derive allowed site_ids from the session cookie's telegram_user_id, never from a client-supplied site_id — add a requireOwnedSite(env, cookie, site_id) helper and use it in every site-scoped route.
   - Add an isolation test: two owners, two sites, one bot each — owner A's dashboard must 404 on owner B's site_id, customer list, CSV and history.
   - Per-owner quotas as config (max sites, messages/day) — enforcement point: the inbound handler before any write, returning a friendly "site limit reached" banner the owner sees in their dashboard.
6. DOCUMENT THE LIMITS: at the end, print a table titled "When to leave the free tier" mapping symptoms → likely ceiling → action (e.g., "Error 1027 banner at 3pm daily" → 100k requests/day → Workers Paid $5/mo; "D1 rows written exhausted" → 100k/day → same action + D1 paid tier).

Output: the full new/changed files, a security-review pass listing every place the code touched a secret (with the fix), and the launch-blocking checklist (10 items max) with each item marked DONE-able in code or a decision.
```

**Expected output:** Abuse is bounded by design, tokens are never exposed, cross-owner access is impossible and tested, and you can see the system's pulse with wrangler tail plus one health endpoint. The leave-the-free-tier table makes growth a plan, not a surprise.

**Next:** P6 writes the docs and landing copy; P7 plans the launch itself.

---

# P6 — Docs, Landing Page & Positioning Copy

**When to run:** Days 36–42 — launch week  
**Model hint:** Any strong writing model; give it your brand voice constraints in the prompt.

**Why this prompt exists:** The README is the landing page for a developer tool, and the docs are the product for a non-developer. This prompt produces: the repo README (with the 60-second quickstart), a docs site structure, and the positioning copy — all aligned on Standby's two differentiators: install-in-60-seconds and your-data-your-D1.

## P6 Prompt (paste verbatim)

```
Write the launch documentation set for Standby — "a website chat widget that turns your Telegram into your inbox." Audience: two personas — (A) a solo developer/freelancer who self-hosts, (B) a non-technical small-business owner who will use the hosted version.

DELIVERABLE 1 — README.md (the landing page):
- Hero: one sentence value prop + the 3-step install (paste snippet, press Start in Telegram, you're live) + a "how it works" 3-node mini-diagram in text.
- "Why Standby" table: 4 rows (vs tawk.to-style inbox tools, vs plain Telegram button widgets, vs Intergram, vs full helpdesks) — each row: what they force on you vs what Standby does. Tone: confident, never trash-talk competitors by name beyond the category.
- Quickstart (self-host): prerequisites (Node 20+, free Cloudflare account, a Telegram account, your own domain), then a numbered 8-step guide from "git clone" to seeing a test message in Telegram, with the exact wrangler commands and where each value (D1 id, KV id, MASTER_SECRET, bot token) comes from.
- Configuration reference table: every wrangler.toml var and dashboard setting, one line each.
- Free-tier honesty section: the numbers (100k req/day, 100k D1 row writes/day, KV 1k writes/day, DO 13k GB-s/day) and what they mean in practical terms ("roughly 25,000 messages/day across all your sites — several hundred small sites"), plus the Error 1027 behavior note.
- FAQ: 8 real questions (Is my data mine? What if Telegram is banned in my country? Why not WhatsApp? Does the visitor need Telegram? What happens when I hit the limits? Can my team answer in one group? Do you store file contents? How do I uninstall cleanly?).

DELIVERABLE 2 — docs/ structure: a file tree for docs (getting-started, self-hosting, customizing, telegram-best-practices, api, troubleshooting) with one-line descriptions; then write the full troubleshooting page (12 items mapped from the hardening prompt's failure modes).

DELIVERABLE 3 — Landing page copy blocks (for the hosted version later): hero headline (≤ 9 words), subhead (≤ 20 words), 3 feature cards (≤ 12 words each + 30-word body), a 3-step how-it-works, and 2 social-proof placeholder paragraphs clearly marked [REPLACE WITH REAL QUOTE]. Voice: plain words, zero jargon, no "revolutionize/seamless/leverage".

Print README.md in full, then the docs tree, then the troubleshooting page in full, then the landing copy blocks.
```

**Expected output:** A README a developer can follow from clone to first message without asking anyone, a troubleshooting page that deflects your future GitHub issues, and landing copy that says what Standby is in one breath.

**Next:** P7 turns all of this into a coordinated launch.

---

# P7 — Launch Plan — Channels, Assets & First-Week Metrics

**When to run:** Days 38–42 — the last prompt of the build series  
**Model hint:** Any strong model; feed it P6's copy and your real domain/links before running.

**Why this prompt exists:** A launch is a checklist, not a vibe. This prompt produces the launch runbook: what to post where on which day, what each channel's asset looks like, and — most importantly — the seven numbers to watch in the first week and the tripwires that tell you whether the product assumption holds.

## P7 Prompt (paste verbatim)

```
Create the launch runbook for Standby's public debut. Inputs you can assume: self-hosted open-core repo live, hosted version deferred until demand exists, one founder, zero budget, ~2 hours/day for launch week.

PRODUCE
1. CHANNEL PLAN (ordered by founder-time ROI, with a one-paragraph rationale each):
   - Product Hunt launch (Tuesday, 00:01 PT): exact PH listing fields — name, tagline (≤ 60 chars, no buzzwords), first-comment draft (the maker's story, 150–200 words, honest about free-tier architecture), 5 screenshot captions.
   - Hacker News Show HN: title options (3, ≤ 80 chars, no clickbait), first-comment with the technical angle (free-tier architecture breakdown is the interesting bit for HN), and the rule: reply to every comment in the first 3 hours.
   - Reddit: which 3 subreddits, per-sub angle (r/webdev = embed snippet walkthrough, r/SideProject = build-in-public numbers, r/Telegram = bots community etiquette), and each post's 200-word body.
   - Telegram communities: 5 channel/group archetypes to target (dev groups, freelance groups, local business groups), and a 120-word template DM to admins asking permission (never spam-post).
   - GitHub: the repo itself as a channel — topics tags, social preview image (describe it), Discussions seeded with 3 questions.
2. LAUNCH WEEK TIMELINE: a table Mon–Sun with Day / Action / Time budget / Success signal for each row. Total ≤ 14 hours across the week.
3. METRICS DASHBOARD (define precisely so they're computable from D1 + a spreadsheet):
   - North star: "first reply sent" (owner replied to a visitor message) per site per week.
   - Funnel: repo view → clone → deploy (wrangler d1 shows migratons? — no: define as "first /start pressed") → site key generated → snippet installed (first widget bootstrap) → first visitor message → first owner reply. Name the event log fields that feed each step (you already have most as D1 rows).
   - Tripwires: "if < 10 deploys after PH + HN combined, the install friction hypothesis is wrong — run a 5-user test before writing more code" — write 3 more tripwires in this exact honest format.
4. FIRST-USER SUPPORT SCRIPT: a 5-message welcome DM sequence for the first 20 users (message 1 within 24 h of their deploy: thank + one question: "What did you install it on?"), and the rule for turning every support conversation into a docs PR the same day.

Format everything as ready-to-paste assets (exact titles, exact first comments, exact DM texts). No strategy platitudes; every line must be executable by one tired founder.
```

**Expected output:** A runbook you can execute on fumes: paste-ready posts, a realistic week timeline, and honest tripwires so week one tells you whether to double down or pivot the distribution.

**Next:** After launch, the series loops: real user feedback becomes the input for P2-style iteration prompts (e.g., 'P8: file sharing' or 'P8: AI auto-reply'), written the same way — context, contract, constraints, expected output.

---

*Generated as part of the Standby product research package. Prompt series text is MIT-licensed — edit freely for your own stack.*
