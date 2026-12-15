# Sites API contract

The plugin's skills (`plugins/nodcut/skills/`) and NodCut's backend both follow this file.
Base URL: `https://api.nodcut.com/sites`. Can be changed with `NODCUT_API_URL`.

- **Auth:** `Authorization: Bearer <session token>`. This is the same 30-day session the web app uses, checked by the shared stack's authorizer
- **Errors:** `{ "error": "<code>", "message": "<detail>" }`, the same shape as the rest of NodCut
- **Times:** ISO 8601 strings

## Login (device-code flow, no auth)

### `POST /cli-login`
→ `200 { code, url, interval, expires_in }`
- `code`: `ABCD-1234`, valid for 10 minutes
- `url`: `https://app.nodcut.com/cli?code=ABCD-1234`
- `interval`: seconds between polls

### `GET /cli-login/{code}`
- `202 { status: "pending" }`
- `200 { token, expires_at, user: { id, name } }`: returned only once, then the code is deleted
- `410 { error: "expired" }`
- `403 { error: "denied" }`: the user clicked Deny

### `POST /cli-login/{code}/approve` (auth: the app's session) and `POST /cli-login/{code}/deny`
Called by the `/cli` page in the app → `204`.
Allowing hands the CLI the approving browser's own 30-day session token (`Bearer` only: the Mini App's `tma` credential is refused). It is delivered once, on the next poll, then deleted.

## Names

### `GET /names/{name}` (auth)
→ `200 { name, available, reason? }`
- `reason`: `invalid` | `reserved` | `taken` | `blocked`
- `available` is `true` when the name is free, or when it already belongs to this user (an update)
- Name rule: `^[a-z0-9]([a-z0-9-]{1,38}[a-z0-9])?$`, 3–40 characters, no `--`

## Deploys

### `POST /deploys` (auth): the whole site as one archive (what the plugin uses)
`{ name, archive: true, renew?, plan? }`
- `renew: true`: for a live site the caller owns, another year (at the price the site was bought at: 50 000 so'm, or 15 000 for a site bought before 2026-12-11; $19 abroad) instead of an update
- `plan: "premium"`: a new site (or a renewal) on the Premium plan, 400 credits / 100 000 so'm a year ($39 abroad)
- `plan: "backend"`: a new site (or a renewal) on the Boshqaruvli year, 600 credits / 150 000 so'm a year ($59 abroad): Premium plus a backend (see Backend below)
→ `201 { deploy_id, upload: { url, headers } }`
- `url`: one presigned `PUT` for the site as a `.tar.gz`, sent with `Content-Type: application/gzip`. The archive may hold the site's files at its top, or under one folder
- On `/uploaded`, the server unpacks it and skips hidden files and folders and `node_modules`. It then checks the files as below (`no_index`, `too_large`, `invalid_files`)

### `POST /deploys` (auth): file by file
`{ name, files: [{ path, size }] }`
- `path`: relative, with `/` separators, no `..`
→ `201 { deploy_id, uploads: [{ path, url, headers }] }`
- `url`: a presigned `PUT` to the staging bucket. The client sends exactly the `headers` given, which include `Content-Type`

Errors:
- `400 invalid_name | invalid_files | no_index | functions_not_allowed` (an archive holding `site.js` or `functions.json`; see Backend)
- `409 name_taken`
- `413 too_large`
- `401 unauthorized`

### `POST /deploys/{id}/uploaded` (auth), body `{ lang? }` (`uz` by default, for the Payme page)
Before the payment opens, every text file is checked. Fields for card numbers, CVV or SMS codes, a password field on a page naming a bank or payment service, and secrets (bot tokens, API keys, private keys) are refused with `400 { error: "unsafe_content", message, file, reason }`, where `reason` is `card_fields`, `password_phishing` or `secret`
The server checks that every file is in staging, then decides what the deploy is:
- **`publish`:** a new site, or a name whose site expired: a year, `cost_credits` 200 (400 with `plan: "premium"`)
- **`renew`:** `renew: true` on a live site the caller owns: a year added to the current end, at the credits the site was bought at (200, or 60 before 2026-12-11)
- **`update`:** a live site the caller owns: new files, the end date stays, `cost_credits` 4

When the NodCut balance holds `cost_credits`, they are taken at once and publishing starts. Otherwise it opens a Payme order: the `standard` pack (200 credits, 50 000 so'm) for a new site's year (an older site's renewal: the `site` pack, 15 000 so'm), or the `basic` pack (50 credits, 12 500 so'm) for an update, which spends the 4 once it is paid. For a `global` account (outside Uzbekistan) it opens a Polar card checkout instead, and the answer carries `amount_usd_cents` next to `amount_uzs`: a year $19 (1900), Premium $39, and before an update the `ai_site` pack, 120 credits for $12, since the 50-credit pack is not sold by card

→ `200 { kind, pay_url, amount_uzs, amount_usd_cents?, order_id, cost_credits, pack_credits?, files }` while a payment is due (`files`: how many files will be published)
→ `200 { kind, state: "paid", cost_credits, balance, files }` when it was paid from the balance

### `GET /names/{name}` also gives `balance` (the caller's credits), `year_credits` (200), `price_uzs`, `premium_credits`, `premium_uzs` and `region` (`uz` or `global`), and for the caller's own live site `yours`, `expires_at`, `update_credits`, `renew_uzs` and `year_credits` (the price it was bought at). A `global` account also gets the card prices in US cents: `price_usd_cents` and `premium_usd_cents` for a new name; `renew_usd_cents`, `update_pack_credits` and `update_pack_usd_cents` for its own site
- `400 missing_files { message, files: [...] }`

### `GET /deploys/{id}` (auth)
→ `200 { deploy_id, name, state, kind?, url?, expires_at?, error? }`

`state`:
- `uploading`
- `awaiting_payment`
- `paid`
- `published`: `url` and `expires_at` are set
- `failed`: `error` is set
- `cancelled`: the payment was cancelled or timed out

Publishing runs when the order is paid. `GET` also starts it if it hasn't run yet, so it is safe to poll.

## Sites

### `GET /sites` (auth)
→ `200 { sites: [{ name, url, state, expires_at, updated_at, entries }] }` (`entries`: form entries stored)

## Forms (https://api.nodcut.com/forms, no auth, any origin)
What a published site's own pages call. The `forms` skill has the rules and `nodcut.json`.

### `POST /forms/{site}/{form}`, body: a JSON object (any Content-Type) or a urlencoded HTML form
→ `200 { ok: true, count, limit?, left? }`. A plain HTML form gets `303` back to its page with `?sent=1` or `?error=<code>`
Errors: `invalid_field` 400 (`field`), `invalid_request` 400, `not_found` 404, `form_full` 409 (`limit`), `slot_taken` 409 (`field`, `value`: a `slots` field's value is already taken as many times as `nodcut.json` allows), `too_large` 413, `rate_limited` 429

### `GET /forms/{site}/{form}?limit=&from=`
→ `200 { form, count, limit?, left?, choices?: { field: { value: count } }, slots?: { field: { max, taken: { value: count } } }, entries?: [{ at, fields }] }`
`slots`: values with a count only, in sort order, up to 500 from `?from=` on (for each `slots` field in `nodcut.json`)

## Entries (https://api.nodcut.com/sites, auth, the site's owner only)

### `GET /sites/{name}/entries?form=&cursor=`
→ `200 { site, forms: [{ name, count, last }], form, entries: [{ id, form, at, fields, done }], cursor? }` (`form`: the given one, else the most recently used)

### `POST /sites/{name}/entries/{form}/{id}/done`, body `{ done }` → `204`
### `DELETE /sites/{name}/entries/{form}/{id}` → `204`
### `GET /sites/{name}/export?form=` → `200 text/csv`
### `POST /sites/{name}/export`, body `{ form }` → `200 { sent: true, count }`: @NodCutBot sends the CSV to the owner's Telegram chat

## Backend (Phase 36)

A site on the Boshqaruvli year can have `site.js`, named handlers that run on NodCut's server, plus `functions.json` (a line per handler and the owner's settings). Only Claude writes them: the app's change by words, or the NodCut connector (`https://mcp.nodcut.com/mcp`, which carries the full guide). They are private, never served from the site.
- An archive (what the plugin sends) holding `site.js` or `functions.json` is refused with `400 functions_not_allowed`
- A page calls a handler at `POST|GET https://api.nodcut.com/forms/{site}/fn/{handler}`, any origin, JSON ≤ 16 KB in, the handler's JSON out. Errors: `404 no_functions | no_handler`, `402 functions_plan | site_expired`, `429 limit_reached` (3 000 calls a day, 30 000 a month a site; body has `resets_at`) or `rate_limited` (60 a minute a visitor), `500 functions_failed`, and the handler's own `400 { error, message }`

## AI models (Phase 46)

A site, or a bot without a site (`name` = `bot_<id>`), can have one AI model: Claude (`anthropic`) or Gemini (`google`). Paid with NodCut credits (the provider's price × 1.5 at 2 cents a credit, at least 1; checked against `daily_cap` and the balance before a call, charged from the real tokens after; a failed call costs nothing) or with the owner's own API key, which is pasted in the app only.

### `GET /ai/models?provider=anthropic|google&site=` (auth)
→ `200 { provider, own_key, models: [{ id, name, credits, typical_credits }] }`: the provider's text models now (cached an hour); `credits: false` means own key only. With `site` and its own key, the list that key sees.

### `GET|PUT|DELETE /sites/{name}/ai` (auth, the owner only)
`PUT { provider, model, key?, system?, greeting?, bubble?, daily_cap? }` → `200 { ai: { provider, model, own_key, key_last4, system, greeting, bubble, daily_cap, typical_credits, updated_at } | null, bubble_allowed }`
- `key`: a new key (checked with the provider), `""` drops it, absent keeps it; `bubble` (the chat on every page) needs Premium (`402 premium_required`); `daily_cap` 1–10 000 credits a Tashkent day, default 50
- Errors: `400 ai_key_invalid | ai_model_unknown | invalid_field`, `404 not_found`
- `GET /sites/{name}/ai/usage` → `{ today, month, days, daily_cap, own_key }`, each day `{ calls, credits, by: [{ source: bubble | bot | fn, calls, credits }] }`

### The bubble and `ctx.ai`
- The bubble posts `POST https://api.nodcut.com/forms/{site}/ai { messages: [{ role, text }] }` → `{ text }` (no auth; 20 messages a visitor an hour, 200 a site a day: `429 rate_limited`)
- A bot script or a backend handler calls `ctx.ai(text | { system?, messages, max_tokens? })` → `{ text, model, input_tokens, output_tokens }`, 2 a run, up to 25 s
- Errors everywhere: `409 ai_not_set`, `429 ai_cap_reached` (body has `daily_cap`), `402 insufficient_credits`, `502 ai_failed`

## Domains (buying one for a site)

Paid in money only (Payme in Uzbekistan, a card checkout abroad), never credits: .com 205 000 so'm / $16, .net 200 000 / $16, .xyz 190 000 / $15 a year. NodCut registers it at its registrar in the owner's name with WHOIS privacy and connects it to the site (`www.` serves the site, the bare domain forwards).

### `GET /domains/search?q=` (auth)
→ `200 { name, region, results: [{ domain, ending, available, reason?, pack_id, uzs? | usd_cents? }], suggestions: [...] }`
- `results`: the typed name in every ending, the typed ending first; `suggestions`: up to a few other free names
- `reason`: `taken` | `premium` (not sold); prices in the caller's region only (`uzs` in Uzbekistan, `usd_cents` abroad)

### `POST /sites/{name}/domains/buy` (auth)
`{ domain, contact: { name, email, phone, country, city, street, house?, zipcode? }, lang? }`
→ `200 { domain, site, state: "awaiting_payment", pay_url, order_id, amount_uzs | amount_usd_cents }`
- `phone` with the country code; `country` ISO 3166 two letters; the registrant confirms the registry's email within 15 days
- Errors: `400 invalid_request` (the field is named), `409 domain_taken`, `404 not_found` (not the caller's site)

### `GET /sites/{name}/domains/{domain}` (auth)
→ `200 { domain, site, state, pay_url?, renews?, error?, refunded_credits?, connection? }`
- `state`: `awaiting_payment` → `registering` → `dns` → `ssl` → `live`, or `failed` (the payment back as credits). Every call moves it on as far as it can
