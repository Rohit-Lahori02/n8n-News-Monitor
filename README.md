# AI & Automation Weekly News Digest (n8n)

An automated n8n workflow that monitors AI/automation news from multiple public RSS
feeds every Monday at 9 AM, uses Google Gemini to distill it into 3–5 key takeaways
plus a trend to watch, and posts a clean digest to Slack (Gmail is a drop-in swap).

---

## Design rationale (the 3–5 sentence writeup)

I monitor three high-signal, independent RSS feeds — **TechCrunch AI**, **VentureBeat AI**,
and **Wired AI** — because cross-referencing multiple outlets surfaces the stories that
actually matter (not just one publisher's angle) and keeps the digest alive even if a
feed goes down. Each feed is fetched by its own HTTP Request node (10s timeout,
Continue-On-Fail) so one slow or broken source can never break the run; a Merge node
waits for all three branches before a single Code node aggregates, de-duplicates, and
filters everything to the last 7 days. The AI node is prompted to act as an analyst and
produce **only** grounded output — "Top Takeaways" (3–5 bullets) and a "Trend to Watch"
paragraph — in Slack markdown, with a low temperature for consistency. If every feed is
empty or unreachable, the workflow skips the AI call entirely and posts a plain
"no news this week" note, so it always closes the loop. The final digest is a dated,
skimmable Slack message with source attribution and a story count in the footer.

---

## Architecture

```
[Manual Trigger] ─┐
                  ├─> HTTP: TechCrunch ─> XML A ─┐
[Schedule Trigger]┘   HTTP: VentureBeat ─> XML B ─┼─> [Merge ×3] ─> [Aggregate]
     Mon 9AM          HTTP: Wired       ─> XML C ─┘  (wait all)      (1 item)
                                                                          │
                                                                          ▼
                                                                    [IF: count > 0]
                                                                  true │        │ false
                                                                       ▼        ▼
                                                          [Gemini summarize]  [Set: "no news"]
                                                                       │        │
                                                                       ▼        │
                                                               [Format digest]  │
                                                                       │        │
                                                                       └─> [Slack] <┘
```

### Node-by-node

| Node | Type | Purpose |
|---|---|---|
| Manual Trigger | Manual Trigger | Run on demand for testing (no waiting for Monday). |
| Schedule Trigger (Mon 9AM) | Schedule Trigger | Cron `0 9 * * 1` — weekly at 9 AM in the workflow's timezone. |
| TechCrunch / VentureBeat / Wired AI | HTTP Request ×3 | Fetch each RSS feed as raw text. **10s timeout + On Error → Continue.** |
| Parse XML A/B/C | XML | Convert each feed's XML to JSON. **On Error → Continue** (so a failed HTTP error-item passes through instead of throwing). |
| Merge Feeds | Merge (Append, 3 inputs) | Waits for **all three** branches (in input order 0=TechCrunch, 1=VentureBeat, 2=WIRED), then emits the combined item set once. |
| Aggregate | Code | Normalizes source names, tracks per-feed success, drops error items, filters to last 7 days, dedupes, **round-robin balances across feeds** (so no single source crowds out others), caps at 15, builds the dynamic footer + state-aware empty message, and **always emits one** item. |
| Has News? | IF | `count > 0` → real digest branch; else → empty-state branch. |
| Gemini 3.5 Flash Lite | Google Gemini Chat Model | The LLM backing the summarizer. |
| Summarize with Gemini | Basic LLM Chain | Sends the prompt + `sourceText` (**no URLs**), returns takeaways + trend, cites source names only. |
| Format Digest | Code | Wraps AI text into the dated Slack digest and appends a **Top stories** list with deterministic Slack `<URL\|title>` links built from real article data. |
| No News Message | Set | Emits the state-aware empty message (`feeds up but no articles` vs `all feeds unreachable`). |
| Send to Slack | Slack | Posts the digest (both branches converge here). |

### Behaviour notes
- **Source normalization** — the digest always shows `TechCrunch`, `VentureBeat`, `WIRED`,
  never the raw channel titles (which were noisy, e.g. "Feed: Artificial Intelligence Latest").
- **Dynamic footer** — e.g. `2/3 feeds succeeded · TechCrunch unavailable · 15 stories analyzed`.
- **Links are never AI-generated** — Gemini is given no URLs and forbidden from emitting any;
  the Format node builds the clickable `<URL|title>` links from the real feed data.
- **Feed→branch mapping is by input order.** The Merge node preserves input order, so branch 0
  is TechCrunch, 1 is VentureBeat, 2 is WIRED. If you reorder the HTTP/XML branches, update the
  `FEEDS` array in the Aggregate node to match.

---

## Design decisions worth calling out

- **HTTP Request instead of the native RSS Read node** — the brief asks for HTTP Request
  node(s), so we fetch raw XML and parse it explicitly with the XML node. (RSS Read would
  also work and is a one-line swap if you prefer.)
- **Why a separate XML node** — n8n Cloud's Code-node sandbox can't `require()` an XML
  parser (no `xml2js` / `DOMParser`), so XML→JSON must happen in the dedicated XML node.
  The Code node then only touches plain JSON.
- **Sequential execution** — n8n runs branches sequentially, not truly in parallel. The
  fan-out + Merge pattern gives the "wait for all three, then aggregate once" guarantee;
  it does not cut wall-clock latency. (Real concurrency would need a single HTTP node fed
  multiple URL items — happy to switch later.)
- **Fault tolerance** — Continue-On-Fail on every HTTP **and** XML node + Aggregate
  filtering means any single feed failing (timeout, 404, malformed XML) degrades the
  digest gracefully instead of breaking the run.
- **Empty-week safety** — Aggregate always outputs exactly one item, so the IF branch can
  reliably route to the "no news" message when `count = 0`.

---

## Setup

### 1. Import
In n8n → **Workflows → Import from File** → select `workflow.json`.

### 2. Credentials
- **Google Gemini** — create a free API key at [aistudio.google.com](https://aistudio.google.com/apikey),
  then in the **Gemini 3.5 Flash Lite** node add a *Google Gemini (PaLM) API* credential.
  Confirm the model in the dropdown: this workflow ships `models/gemini-flash-lite-latest`
  as a placeholder — **pick the exact "Flash Lite" model your key exposes** (n8n populates
  the list live from your API).
- **Slack** — add a *Slack API* credential (bot token) with `chat:write` scope, invite the
  bot to your channel, and set the channel in the **Send to Slack** node (default `#ai-news`).

### 3. Test
Click **Test workflow** (fires the Manual Trigger). You should see a digest land in Slack.

### 4. Activate
Toggle the workflow **Active** so the Monday 9 AM schedule runs automatically.

---

## Swapping Slack → Gmail

Replace the **Send to Slack** node with a **Gmail** node:
- Resource: *Message*, Operation: *Send*
- **To:** your address · **Subject:** `Weekly AI & Automation Digest`
- **Message:** `={{ $json.digest }}` (set *Email Type* to Text, or convert the markdown to HTML)
- Add a *Gmail OAuth2* credential.

Both the digest and "no news" branches feed the same output node, so only that one node changes.

---

## Public / inspectable link

- Primary: **this GitHub repo** — `workflow.json` is fully importable and inspectable.
- Secondary: share the workflow from n8n Cloud (**Share** / read-only link) and/or attach a
  screenshot of a successful run.

## Files
- `workflow.json` — the importable workflow.
- `prompts.md` — the exact Gemini prompt + model, and the AI prompts used to design this build.
- `sample-digest.md` — example Slack output (normal week and empty week).
