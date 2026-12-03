# Monetization

How NoNews can pay for itself without breaking the promises in [[Philosophy]].
Short term: reader donations through Ko-fi (the donate button on the About tab). This document
covers what NoNews costs to run, which revenue models fit, which ones don't, and a staged plan.

Status: decisions in section 5 were made on 2026-12-02. Cost figures are estimates from list prices and should be replaced with real
numbers from the Anthropic console after a week of scheduled runs.

## 1. The constraint: money must not change the editorial calls

Most news monetization pays for attention: ads pay per view, and engagement drives
subscriptions. That incentive is what produces outrage and clickbait, the thing NoNews exists
to avoid. So every revenue idea must pass two tests:

> 1. **Incentive:** Would this revenue grow if the feed became more sensational or more addictive?
> 2. **Influence:** Could whoever pays us gain a say over what we cover?

If the answer to either is yes, NoNews doesn't take it. Revenue that is neutral to both, or that
grows only when NoNews is more trustworthy, is a candidate. The first test is about attention,
not length: a member perk such as longer explainers is fine.

The influence test is backed by a published independence policy. Advertisers, sponsors,
grant-makers and donors get no say over sources, the policy, or individual stories.

One more constraint:
- **The code is open source under the AGPL.** Anyone can run their own NoNews. What can't be
  copied is the trust and the hosted service, so the revenue should come from the service, not
  from locking up the code.

## 2. What it costs to run

| Item | Estimate | Notes |
| --- | --- | --- |
| Classification (Claude Opus 5.5, `low` effort) | **$0.007 per article (measured)** | Measured on the [[Classifier Eval]]. About 210 output tokens ($0.004) plus the ~3.8k-token policy read from the prompt cache. Before the caching fix ([#11](https://github.com/JustinGOrefice/NoNews/pull/11)) it was $0.023. |
| Same, run through the Batch API | ~half of the above | Fine for a 30-minute schedule, because results don't need to be instant. |
| Volume | ~300–600 new articles/day | 15 sources. The prefilter removes some before any AI call. |
| **Classification total (Opus 5.5)** | **~$65–130 / month** | 9k–18k articles a month at $0.007. The Batch API would roughly halve it. |
| Classification with Sonnet 5.5 | ~$33–65 / month ($0.0036 per article, measured) | Matches Opus on selection, but failed the eval's balance check (mirrored stories treated alike 6/12 against Opus's 9/12). Not used for now. |
| Classification with Haiku 5.5 | ~$2–5 / month ($0.00025 per article, measured) | Failed the eval: rejects too many good stories (Good News 80%, Deep Dives 67%). |
| Classification with a local model | $0 per article | Needs an always-on GPU machine. On the eval, gpt-oss:20b let in about a quarter of the stories that should be rejected, so not for the public feed. |
| Backend hosting (small VM + SQLite) | ~$5–20 / month | The API is read-only and light. |
| Apple Developer Program | $99 / year | Required for the App Store. |
| Google Play developer account | $25 once | |
| Domain, email | ~$2–5 / month | |

**Rough total: about $80–165 a month, or $1,000–2,000 a year,** mostly the AI. Cost levers:

1. ~~**Measure caching.**~~ **Done.** The eval found the cache was written on every call and
   never read. Fixing it ([#11](https://github.com/JustinGOrefice/NoNews/pull/11)) cut
   classification about 3×. Now 82 of 86 calls read the cached policy.
2. ~~**Test cheaper models against the eval set.**~~ **Done 2026-12-02.** Haiku 5.5 failed on
   selection, and Sonnet 5.5 failed on balance, so Opus 5.5 stays (see [[Classifier Eval]]).
   A worked example in the policy might bring Sonnet up to Opus's level, which would halve
   classification cost.
3. **Batch API.** Classifying each 30-minute batch through the Batch API would roughly halve
   the remaining cost.

Costs grow with the number of *sources*, not the number of *readers*. Each article is
classified once, however many people read it. That's unusual, and it's good news: reader growth
barely raises costs, so modest donations can cover a large audience.

## 3. Revenue options

| Option | Fits the constraint? | Revenue potential | Effort | Verdict |
| --- | --- | --- | --- | --- |
| **Donations** (Ko-fi, one-off and monthly) | Yes: grows with trust | Low to medium | Done (PR #5) | **Now** |
| **Membership with extras** (no paywall on news) | Yes, if extras are convenience features, not news | Medium | Medium | **Next, once there's an audience** |
| **Grants** (journalism, civic-tech and media-literacy funders) | Yes, with an independence policy | Medium, one-off | High (applications) | **Worth pursuing** |
| **Nonprofit structure** | Yes, and it improves donation and store rules | Unlocks the above | High (legal) | **Fiscal sponsor now, nonprofit later** |
| **API/licensing of the filtered feed** to schools, libraries, apps | Yes: buyers pay for neutrality | Medium | Medium | **Later** |
| **Hard paywall / subscription required** | Partly: no engagement incentive, but it shuts out readers | Medium to high | Medium | **No.** Calm, neutral news should be free to read. |
| **Sponsorship** ("Today's feed supported by …") | Risky: the policy rejects `commercial` stories, and a sponsor looks like influence | Medium | Low | **No**, except possibly foundation underwriting with a published independence policy |
| **Display or programmatic ads** | No: they pay for attention and tracking | Low at this size | Low | **No** |
| **Affiliate links** | No: they reward pushing products | Low | Low | **No** |
| **Selling data** | No | — | — | **Never** |

### 3.1 Donations (now)

- Ko-fi, one-off and monthly. The button only appears on the About tab, never in the feed
  (PR #5).
- Tell readers, honestly, what donations pay for. A small public "costs and funding" page
  covering monthly AI and hosting costs against donations fits the transparency principle and
  is one of the best-converting donation pitches.
- **Store rules are the main risk.** Apple and Google treat donations to individuals differently
  from donations to registered nonprofits, and enforcement is uneven. The button is off in phone
  builds by default until the current rules are checked for each store and country. Becoming a
  nonprofit removes most of this uncertainty (see 3.4).
- **Realistic expectations:** donations typically come from a small percentage of regular
  users. Covering ~$150/month needs on the order of 30–50 monthly supporters at $3–5.

### 3.2 Membership with extras (next)

Everyone keeps free access to all the news. Members get conveniences that cost something to
run or build:

- Personalization synced across devices (see [[Personalization]]; free
  personalization stays on-device).
- The daily digest by email.
- Saved stories and reading history across devices.
- Early access to new sections or regions, such as local Decisions.

Two rules: never put a story behind the membership, and never make free readers' feeds worse to
push upgrades. On phones, a membership sold inside the app must go through Apple's and Google's
in-app purchase systems, whose commission (typically 15% for small developers) eats into
revenue. Selling it on the web avoids that, but store rules on linking to web purchases vary by
country.

### 3.3 Grants

Journalism, civic-tech and media-literacy funders back projects that reduce polarization and
improve the information ecosystem. That is NoNews's pitch. Grants suit one-off costs: the eval
set, the policy review, local-government sources, and accessibility work.

- **Needs:** a clear mission statement ([[Philosophy]]), usage numbers, and often a nonprofit
  or fiscal sponsor.
- **Risk:** funder influence, real or perceived. Publish every funder and the independence
  policy.

### 3.4 Nonprofit structure (fiscal sponsor now)

A 501(c)(3), or a fiscal sponsor as a first step, would make donations tax-deductible. It would
also make donation links in the apps much safer under store rules, and is often required for
grants. The cost is legal setup, annual filings, and a board. A fiscal sponsor provides most of
the benefits sooner, for a percentage fee.

### 3.5 Licensing the filtered feed (later)

The output is a neutral, sourced, sectioned stream of what actually changed. That could be
useful to schools (civics and media literacy), libraries, newsletters, and other apps. Charging
institutions for API access or bulk licensing keeps it free for individual readers. Before
this, check each source's terms. Republishing summaries commercially may need permission, even
though NoNews links to every original.

## 4. Staged plan

1. **Now (pre-launch):** ship the Ko-fi button (done, PRs #5 and #9). Measure real AI costs for
   a week. Test cheaper models against the eval set. Write and publish the independence policy.
   Explore fiscal sponsors.
2. **Launch:** a public "costs and funding" page. Donations only.
3. **3–6 months after launch:** if there's a steady audience, add the membership with
   extras. Start grant applications. Decide whether to become a full nonprofit.
4. **Later:** offer feed licensing to institutions, if there's demand.

## 5. Decisions

Decided on 2026-12-02:

- [x] **Revenue tests:** every revenue idea must pass both tests in section 1, incentive and
      influence.
- [x] **Ruled out permanently, and said publicly:** ads, affiliate links, hard paywalls and
      selling data.
- [x] **Costs-and-funding page:** published at launch.
- [x] Production model: **decided 2026-12-02.** Use the cheapest model that matches Opus 5.5's
      results on the eval set, batched where possible. Until the eval set exists, Opus 5.5 stays.
- [x] **Fiscal sponsor:** explore one now. It's cheap to look into, makes donation links safer
      under store rules, and opens up grants. A full nonprofit can come later.
- [x] **Donors and funders:** the project owner handles donor and funder relations. The
      independence policy is published in this wiki before any grant application.
