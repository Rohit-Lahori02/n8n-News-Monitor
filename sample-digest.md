# Sample output

Illustrative examples of what lands in Slack. (Content is representative — the real digest
reflects that week's actual feeds.)

---

## Normal week (all 3 feeds up)

> **🗞️ Weekly AI & Automation Digest — July 22, 2026**
>
> **Top Takeaways**
> - OpenAI and Google both shipped cheaper long-context model tiers this week, intensifying
>   the price war on high-volume inference (TechCrunch, VentureBeat).
> - Enterprise "agentic automation" moved from demos to production, with two Fortune 500
>   rollouts reported (VentureBeat).
> - New EU guidance clarified transparency obligations for AI-generated content (WIRED).
> - A wave of open-weight small models narrowed the gap with frontier models on coding
>   benchmarks (TechCrunch).
>
> **Trend to Watch**
> The center of gravity is shifting from raw model capability to cost-efficient deployment
> and governance. Expect the next quarter to be defined less by benchmark records and more by
> who can run capable models cheaply, safely, and with clear provenance.
>
> **🔗 Top stories**
> • <https://example.com/openai-tier|OpenAI ships cheaper long-context tier> _(TechCrunch)_
> • <https://example.com/agentic|Two Fortune 500s put AI agents in production> _(VentureBeat)_
> • <https://example.com/eu-transparency|EU clarifies AI content transparency rules> _(WIRED)_
>
> ---
> _3/3 feeds succeeded · 15 stories analyzed_

Note: source names are normalized (TechCrunch / VentureBeat / WIRED), Gemini cites names
only, and the links under **Top stories** are built from real article data — never by the AI.

---

## Fault-tolerant week (one feed down — e.g. TechCrunch unreachable)

Same layout, but the footer reflects the degraded run and TechCrunch simply doesn't appear:

> ---
> _2/3 feeds succeeded · TechCrunch unavailable · 15 stories analyzed_

---

## Empty state A — feeds reachable, but no new articles

> 📭 **Weekly AI & Automation Digest — July 22, 2026**
>
> All reachable feeds returned no new AI articles in the last 7 days.
>
> ---
> _3/3 feeds succeeded · 0 stories analyzed_

---

## Empty state B — all feeds unreachable

> ⚠️ **Weekly AI & Automation Digest — July 22, 2026**
>
> Couldn't reach any news feeds this run (TechCrunch, VentureBeat, WIRED). No digest
> generated — will retry next Monday.
>
> ---
> _0/3 feeds succeeded · TechCrunch, VentureBeat, WIRED unavailable · 0 stories analyzed_

Both empty states skip the Gemini call entirely (routed by the `Has News?` IF node when
`count = 0`), and the wording distinguishes "quiet week" from "infrastructure problem."
