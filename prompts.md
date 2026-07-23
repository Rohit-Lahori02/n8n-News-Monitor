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

- **Tool:** Claude (Claude Code / Opus), used conversationally over multiple turns to plan
  the architecture, then generate and revise the actual `workflow.json`, `README.md`, and
  this file.

Below are my actual prompts, verbatim, in the order I gave them.

**Prompt 1 (kickoff, after pasting the assignment brief):**
> I made a new github repo in n8n folder so give me steps on how will we be implementing
> this.. and how the implementation would look like, lets plan and then implement the code
> after i say.. you can ask me any additional questions needed to understand better.

**Prompt 2 (after reviewing the proposed architecture):**
> can we add a manual trigger button as well for testing. also make sure the 3 HTTP request
> nodes run in parallel, need to take care of latency as well. Use the correct Merge pattern
> so we wait for all three branches, then Aggregate once.
>
> Also make sure if one of the news feeds fail the entire workflow doesnt break. Use
> Continue On Fail on each HTTP Request, and Aggregate should only process successful
> responses. If zero feeds succeed after the 7 day filter skip the AI call and send a
> message like "no news this week" to slack or gmail.

**Prompt 3 (scaling back parallelism, asking about XML parsing):**
> remove timeouts for now we will check that later lets do it sequentially for now.. also
> should we add XML node after http request to convert xml text to json or we should avoid
> it??

**Prompt 4 (locking model, timeout, and third feed):**
> keep a 10 second timeout for each http request just in case any news source fails.. also
> we will use gemini 3.5 flash lite for this and lets move to wired.

**Prompt 5 (greenlight to build):**
> fine build it now.

**Prompt 6 (after running two live tests, with the actual Slack output pasted in):**
> I did two tests for this workflow
>
> test 1 - normal run with all 3 feeds available
> [pasted the full Slack digest output from test 1]
>
> test 2 - Fault-tolerance run with the TechCrunch URL intentionally invalid:
> [pasted the full Slack digest output from test 2]
>
> the fault test passed.. but have changes to be made.
>
> 1. Normalize source names to exactly TechCrunch, VentureBeat, and WIRED instead of using
> channel titles.
> 2. include in footer "2/3 feeds succeeded · TechCrunch unavailable · 15 stories analyzed"
> Adapt the values dynamically for each run.
> 3. Do not let Gemini reproduce article URLs. One test showed that it changed a URL, which
> can create broken links. Gemini should cite source names only.
> 4. also can we change the [title](URL) to <URL|Article title>
> 5. also distinguish between feeds succeeded but contained no recent articles and all feeds
> failed.
>
> any other changes you think we could do based on the message output i have given above??

(Claude also independently flagged and fixed a diversity bug visible in the test 1 output:
the footer only listed 2 of 3 sources even though all 3 feeds succeeded, because the old
aggregation logic let one high-volume feed crowd out the others under the 15-item cap. Fixed
with round-robin balancing across feeds.)

**Prompt 7 (final tuning):**
> apply temperature, Do not add HTTP retries. The three feeds already provide redundancy,
> and sequential execution plus retries would increase worst-case latency.
