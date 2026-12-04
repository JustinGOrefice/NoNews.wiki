# How it works

```
 15 allowlisted RSS feeds ──► fetch & dedupe ──► keyword prefilter ──► Claude classifier ──► SQLite ──► API ──► app
 (primary sources, public     (canonical URLs,    (drops obvious         (section, reject reason,
  broadcasters, science,       same headline)      celebrity/drama)       neutral rewrite, scores)
  sports)
```

1. **Sources** ([`backend/src/nonews/sources.py`](https://github.com/JustinGOrefice/NoNews/blob/main/backend/src/nonews/sources.py)): a short
   allowlist. Nothing comes from social media or aggregators. Limiting sources is the main
   defence against misinformation.
2. **Prefilter** ([`prefilter.py`](https://github.com/JustinGOrefice/NoNews/blob/main/backend/src/nonews/prefilter.py)): cheap keyword rules reject
   obvious noise ("slams", "red carpet") before any AI call.
3. **Classifier** ([`classify.py`](https://github.com/JustinGOrefice/NoNews/blob/main/backend/src/nonews/classify.py)): Claude (`claude-opus-5-5`)
   reads each headline and feed summary and applies the
   [editorial policy](https://github.com/JustinGOrefice/NoNews/blob/main/backend/src/nonews/editorial_policy.md). It returns structured JSON: the
   section or a reject reason, a neutral headline, a 2–3 sentence summary, "why it matters", and
   substance/sensationalism scores. A second call, the slant reviewer
   ([`review_policy.md`](https://github.com/JustinGOrefice/NoNews/blob/main/backend/src/nonews/review_policy.md)),
   checks each included rewrite against fixed balance standards and corrects it; it never
   changes what gets in. Both run through the Message Batches API at half price by default. For
   local runs, a model served by Ollama can do this step instead (see [[Backend Setup]]).
4. **Feed**: the API shows only included stories with substance ≥ 3 and sensationalism ≤ 2.
   Each story records which policy version and which model classified it.

## Policy version

`POLICY_VERSION` is the first 12 hex characters of the SHA-256 of
`editorial_policy.md` and `review_policy.md` ([`pipeline.py`](https://github.com/JustinGOrefice/NoNews/blob/main/backend/src/nonews/pipeline.py)). **Any** edit to either
file, even a comment or whitespace, produces a new version. The file is sent to Claude verbatim
as the system prompt, so it stays in the repository and changes go through a reviewed pull request.
