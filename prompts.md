# Prompts & AI model

## AI model used in the workflow

- **Provider:** Google Gemini (free tier, via n8n's *Google Gemini Chat Model* node)
- **Model:** Gemini 3.5 Flash Lite (`models/gemini-flash-lite-latest` placeholder — select the
  exact Flash Lite ID from the node's live model dropdown)
- **Why:** Flash Lite is cheap/fast, more than capable for summarizing ~15 short news items,
  and free-tier friendly. The digest task is light, so a lite model keeps latency and cost low.

---

## The production prompt (inside the "Summarize with Gemini" node)

`{{ $json.sourceText }}` is injected by the Aggregate node — a numbered list of this week's
articles (source, snippet, link).

```
You are a senior technology analyst writing a concise weekly digest of AI and automation
news for a busy product team.

Below are this week's articles (numbered, with source name and snippet — links are
deliberately omitted):

{{ $json.sourceText }}

Use ONLY the information above. Do not invent facts or statistics. Do NOT output any URLs,
links, or markdown links of any kind — cite sources by their name in parentheses only,
e.g. (WIRED) or (TechCrunch, VentureBeat).

Respond in Slack-friendly markdown, formatted EXACTLY as:

*Top Takeaways*
- 3 to 5 bullet points, each one sentence, capturing the most important developments. Group
  related stories together and cite the source name(s) in parentheses.

*Trend to Watch*
One short paragraph (2-3 sentences) on the biggest underlying theme across these stories.

Be tight and skimmable. No preamble, no closing remarks.
```

### Prompt design choices
- **Role framing** ("senior technology analyst") sets tone and altitude.
- **"Use ONLY the information above… do not invent"** grounds the model against hallucinated
  facts — important when summarizing real news.
- **No URLs passed in, and links explicitly forbidden** — during testing Gemini altered an
  article URL, producing a broken link. The fix is twofold: the article list fed to the
  model contains **no URLs at all**, and the prompt bans link output. All links in the final
  digest are instead built deterministically in the Format node from the real article data
  (Slack `<URL|title>` format), so they can never be mangled.
- **Explicit output format** (`*Top Takeaways*` / `*Trend to Watch*`) gives a predictable,
  parseable shape and uses Slack's single-asterisk bold markdown directly.
- **"3 to 5 bullets"** matches the assignment's key-takeaways requirement.
- **"No preamble, no closing remarks"** strips filler so the Slack message stays skimmable.

---

## AI tools/prompts used to DESIGN this workflow

- **Tool:** Claude (Claude Code / Opus).
- **How it was used:** iteratively planned the automation architecture — node topology,
  the fan-out + Merge pattern, Continue-On-Fail fault tolerance, the empty-week fallback
  branch, and the n8n Cloud sandbox constraint that forces a dedicated XML node.

Representative design prompts used:

1. *"Build an automated n8n workflow that monitors competitor/industry AI news weekly,
   summarizes with AI, and delivers a digest to Slack or email. Plan the architecture first."*
2. *"Add a manual trigger for testing. Make the 3 HTTP requests fan out and use the correct
   Merge pattern so we wait for all three branches, then aggregate once."*
3. *"Make it fault tolerant: Continue-On-Fail on each HTTP request; Aggregate only processes
   successful responses. If zero feeds succeed after the 7-day filter, skip the AI call and
   send a 'no news this week' message."*
4. *"Should we add an XML node after the HTTP request to convert XML to JSON, or avoid it?"*
   → Established that n8n Cloud's Code sandbox can't parse XML, so a dedicated XML node is required.
5. *"Keep a 10s timeout per HTTP request; use Gemini 3.5 Flash Lite; switch the third feed to
   Wired so all three are uniform RSS 2.0."*
6. *"Normalize source names to TechCrunch/VentureBeat/WIRED; add a dynamic 'X/3 feeds
   succeeded · … unavailable · N stories analyzed' footer; stop Gemini reproducing URLs;
   render links as Slack `<URL|title>`; distinguish 'feeds up but no articles' from 'all
   feeds failed'."* — This round also fixed a diversity bug found in testing (one busy feed
   crowding out others under the 15-item cap) by round-robin balancing across feeds.
