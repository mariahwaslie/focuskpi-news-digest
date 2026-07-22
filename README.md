# Weekly AI News Digest — n8n Workflow

This is an n8n workflow I built for the FocusKPI take-home. It checks a few AI and
marketing-tech news feeds once a week, has an LLM pull out the handful of stories that
actually matter, and posts a clean digest to Slack every Monday morning.

## The short version (design choices)

I picked three feeds instead of the required two, mostly because I wanted them to cover
different corners of FocusKPI's world rather than say the same thing three times:
VentureBeat for enterprise AI, MarTech for the marketing-tech side, and MarkTechPost for
the more technical ML/model news. The main thing I cared about architecturally was not
making the AI do work that plain code does better. So a Code node does all the boring,
rule-based stuff first (filtering to the last week, dropping duplicate stories, trimming
the list down), and the AI only does the part it's actually good at, which is reading
everything and deciding what's worth reporting. I told it to act like it's doing
competitive intelligence _for FocusKPI specifically_, and to hand back JSON instead of
prose so I could format the digest myself in code and not depend on the model formatting
it nicely. What comes out is 3-5 takeaways, each with a one-line "why this matters for
FocusKPI" and a link to the source.

## How it's wired

```
Schedule Trigger -> 3 RSS feeds -> Merge -> Code (clean up) -> OpenAI -> Code (format) -> Slack
```

| Node                 | What it does                                                                                                                       |
| -------------------- | ---------------------------------------------------------------------------------------------------------------------------------- |
| Schedule Trigger     | Fires every Monday at 9 AM                                                                                                         |
| RSS Read (x3)        | Pulls VentureBeat, MarTech, and MarkTechPost                                                                                       |
| Merge                | Combines all three into one list                                                                                                   |
| Code (clean up)      | Normalizes the fields, keeps only the last 7 days, dedupes by URL, sorts newest-first, caps at 20, trims each snippet to 700 chars |
| OpenAI (gpt-4o-mini) | Reads the cleaned articles, returns 3-5 takeaways as JSON                                                                          |
| Code (format)        | Parses that JSON and builds the Slack message                                                                                      |
| Slack                | Posts it to the #news-digest channel                                                                                               |

## A few decisions worth explaining

**Why these feeds.** I wanted three angles on FocusKPI's space, not three versions of the
same headline. One thing I ran into: I originally planned to use The Batch for the ML news,
but it turns out they don't publish an RSS feed at all, so I checked each feed actually
worked and swapped in MarkTechPost.

**Why clean the data before the AI sees it.** Figuring out whether something is recent, or
whether two feeds are pointing at the same story, is exactly the kind of thing code should
do - it's deterministic and it's basically free. Making the model do it would cost tokens
and be less reliable. So the Code node handles all of that, and by the time the AI runs it's
looking at a short, clean list.

**Why cap it at 20.** Even after filtering, a busy week can leave you with a lot of
articles, and if you dump 50 of them on a model and ask for the top 5, it actually gets
worse at picking - the important stuff gets lost in the pile. 20 (trimmed to 700 characters
each) gives it enough to choose from without burying the signal, and it keeps the cost tiny.

**Why gpt-4o-mini.** This isn't a hard task - it's picking themes out of ~20 short
summaries - so a small, cheap model does it fine. No reason to pay for a bigger one.

**Making it not break.** The formatting node checks a couple of possible spots for the AI's
output instead of assuming one exact shape, wraps the JSON parsing in a try/catch, and if
there's genuinely no news that week it posts a short "nothing major this week" note instead
of an empty or broken message.

## The prompt I used

```
You are a competitive-intelligence analyst supporting FocusKPI, a data-science and AI consulting firm that helps enterprises with marketing analytics, attribution modeling, personalization ML, and AI agents.

Below is a set of news articles from this past week. Read them and identify the 3–5 most important developments a firm like FocusKPI should be aware of. Prioritize the most significant, industry-shaping stories, not just the newest.

For each one, consider not just what happened, but why it matters to a data-science/AI consultancy and its enterprise clients.

Return ONLY a JSON array — no markdown, no code fences, no commentary. Use exactly this structure:
[{"headline": "...", "takeaway": "1-2 sentences", "why_it_matters": "1 sentence", "source_url": "the URL from the articles"}]

Rules:
- Base everything ONLY on the provided articles below. Do not invent facts or URLs.
- Pick source_url only from the articles given to you.
- If there isn't enough material, return a single-object array noting no major developments this week.

Here are the articles:
{{ JSON.stringify($json.articles, null, 2) }}
```

## Tools I used

- **OpenAI gpt-4o-mini** for the summarization step in the workflow.
- **Claude (Anthropic)** — build assistant. I hadn't used n8n before, so I used it to plan
  the architecture, learn the platform, and debug as I went. Condensed version of what I asked:

- I'm new to n8n — walk me through how it actually works, what a node is, and how
  data moves between them.
- Which public news sources and RSS feeds would be most relevant here, given
  FocusKPI works in marketing analytics, attribution modeling, and AI agents? I
  want sources that cover their space, not generic AI news.
- Here's the assignment — help me think through the architecture before I build
  anything. What would a strong version of this look like, and what should I _not_
  do?
- What are the tradeoffs between using HTTP Request nodes vs. n8n's RSS Read node
  for pulling feeds?
- How many feeds and how many articles should I send the model before quality
  degrades? Explain the reasoning, not just a number.
- Walk me through the JavaScript for the filtering/dedupe/sort logic, but don't give
  me the answers — I want to write it myself and be able to explain it later.
- My AI node is returning generic summaries with example.com URLs instead of my real
  articles. Help me figure out why.
- Why is my dedupe filter returning an empty array?
- The AI returns JSON nested a few levels deep — help me write an extraction step
  that's resilient to that structure changing.
- Given the brief says reasoning matters more than complexity, what should I
  deliberately _not_ add to this?

## Running it

`FocusKPI Weekly AI News Digest.json` has the whole thing and can be imported into any n8n instance. n8n leaves
credentials out of the export, so you'd plug in your own OpenAI and Slack accounts to run it.

## If I kept working on it

- Remember which stories I've already sent so the same one never shows up two weeks running.
- Rank by importance instead of just recency - either by counting how many feeds carry a
  story, or pulling in something like Hacker News points.
- Redo the Slack output in Block Kit for nicer formatting.
