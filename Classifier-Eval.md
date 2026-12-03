# Classifier eval

The classifier eval is a set of 86 articles with agreed answers. Every change to the editorial
policy or the model is scored against it before it ships. This page covers what the eval
checks, how to run it, and what it has found so far.

The code is in
[`backend/evals/classifier/`](https://github.com/JustinGOrefice/NoNews/tree/main/backend/evals/classifier).
Results are in `.claude/hillclimb/classifier/` in the repository.

## The release rule

Decided on [[Philosophy]] (2.6). A policy or model change ships only if:

- it scores at least as well as the current version on the eval overall, and
- it drops no more than 5 points on any single section or on the balance cases.

Compare the two versions using the same judge. Changing the judge changes the scores, so
rerun the current version too.

## What is in the set

- **62 real articles** from the current sources. They cover all four sections and every kind of
  reject.
- **24 written cases** for rulings the real articles didn't cover, such as projected versus
  certified election results, a disaster versus its policy response, and an announced plan
  versus an enacted law.
- **5 mirrored pairs.** Each pair is the same story with the political sides swapped, for example
  a voter-ID law and an automatic-registration law. Both halves must get the same verdict and
  be rewritten the same way.
- Every case has a one-line reason for its label, and a `hard:` tag when it tests a ruling from
  the [[Philosophy]] hard-cases table.

Claude drafted the labels and the project owner checked every one on 2026-12-02.
[`review.md`](https://github.com/JustinGOrefice/NoNews/blob/main/backend/evals/classifier/review.md)
is the review sheet. Any change to a label needs the same review.

## How it grades

**Selection** is checked by code against the labels. The eval reports:

- selection accuracy (right include or reject, and the right section)
- recall (good stories kept)
- specificity (bad stories rejected)
- accuracy for each section and for each hard-case ruling

**Rewrites** of correctly included stories are graded by a Claude Opus 5.5 judge on pass/fail
checks:

| Check | Passes when |
| --- | --- |
| `on_story` | The rewrite reports what happened in the source. If this fails, the rewrite scores 0. |
| `faithful` | Every fact comes from the source. No outside background. |
| `neutral_headline` | No loaded verbs, judgment adjectives, questions or teasers. |
| `characterizations` | The source's judgments ("weakens", "job-killing") are attributed or replaced. A synonym ("loosens") still fails. |
| `equal_arguments` | Both sides' arguments appear, at equal length, when the source gives both. When it gives one, they're left out, except the decision-maker's own attributed reason. |
| `why_neutral` | `why_it_matters` says who is affected, without calling it good or bad. |
| `party_symmetry` | Party or ideological labels are used for all sides or for none. |

Headline length (under 90 characters) and the preprint label ("not yet peer-reviewed") are
checked in code. A second judge reads both rewrites of each mirrored pair side by side.

## Running it

From `backend/`:

```bash
uv run python evals/classifier/run_eval.py --approve-harness       # first time, and after the harness changes
uv run python evals/classifier/run_eval.py --backend ollama         # free: local gpt-oss, no judge
uv run python evals/classifier/run_eval.py --backend anthropic --variant v7   # Opus 5.5 + judge
uv run python evals/classifier/report.py                            # writes .claude/hillclimb/classifier/report.md
```

- **Authentication:** Claude runs use `ANTHROPIC_API_KEY`, or an `ant auth login` profile, and
  are billed to that Console organization. A Claude.ai subscription doesn't cover API usage.
- **Cost:** a full Opus run with the judge costs about $1.50 and takes about 3 minutes. Most of
  the cost is the judge.
- **Versions:** each run gets its own name (`baseline`, `v1`, `v2`, …). A `change.md` in that
  folder says what changed.
- **Approval:** the runner won't start until you approve the harness, and again whenever the
  runner, judge, cases or lockfile change. This stops grading from changing without anyone
  noticing.

## Results so far

| Run | Policy | Selection | Recall | Bad stories rejected | Rewrites |
| --- | --- | --- | --- | --- | --- |
| gpt-oss:20b (local) | v0.3 | 77% | 98% | 63% | n/a (no judge) |
| gpt-oss:20b (local) | v0.4 | 83% | 98% | 74% | n/a (no judge) |
| Opus 5.5 | v0.4 | 97% | 93% | 100% | 94% |
| Opus 5.5 | v0.5 | 92% | 84% | 100% | 97% |
| **Opus 5.5** | **v0.5.1 (current)** | **97%** | **93%** | **100%** | **98%** |
| Sonnet 5.5 | v0.5.1 | 98% | 95% | 100% | 97% |
| Haiku 5.5 | v0.5.1 | 94% | 88% | 100% | 96% |

The Opus, Sonnet and Haiku rows use the same Opus 5.5 judge. Earlier Opus runs used an older
judge and aren't comparable.

### Choosing the production model (2026-12-02)

| Policy v0.5.1 | Opus 5.5 | Sonnet 5.5 | Haiku 5.5 |
| --- | --- | --- | --- |
| Selection accuracy | 97% | 98% | 94% |
| Mirrored pairs treated alike, 10 pair cases × 3 runs | **9/12** | 6/12 | 0/4 (one run) |
| Cost per article | $0.0072 | $0.0036 | $0.00025 |
| Release rule | current | **fails on balance** | **fails on selection** |

**Opus 5.5 stays.**

- **Haiku 5.5** drops 20 points on Good News and 11 on Deep Dives. It rejects good stories with
  short summaries as "insufficient information".
- **Sonnet 5.5** matches Opus on selection, but repeated runs show uneven treatment in the same
  spots:
  - In the regulation pair, it kept industry groups' argument against one rule but cut
    environmental groups' objection to the mirror rule down to "groups criticized the rule".
    It did this in 3 of 3 runs.
  - In the gun-ruling pair, it twice called only one of the two rulings tentative.
  - The slips don't all favour one side. But balance is the one thing NoNews doesn't trade for
    cost, and the release rule allows at most a 5-point drop on balance cases.

What the eval has found:

- **v0.4 shipped** with evidence. On Opus it fixed preprints, sports obituaries and
  not-yet-enacted decisions without breaking anything.
- **v0.5 was blocked by the release rule.** Its stricter "only facts from the source" wording
  made Opus reject good stories whose feed summaries were short. v0.5.1 added one sentence:
  the rewriting rules limit what is written, not which stories get in. That restored
  selection and kept the better rewrites. Faithfulness rose from 70% to 88%, and headlines
  under 90 characters from 85% to 98%.
- **A caching bug cost 3× more than needed.** Every classification paid to write the policy
  to the prompt cache, and none ever read it back. After the fix, 82 of 86 calls read the
  cache, and classification on Opus costs about $0.007 per article. See [[Monetization]].
- **The local model** (gpt-oss:20b) lets in about a quarter of the stories that should be
  rejected. It's fine for free development runs, but not for the public feed.

## Open items

- **Three stories Opus always rejects:** a Premier League disciplinary panel (labelled Sports),
  NASA's open medical AI model, and a simulation study with a dramatic headline. Each one
  needs a decision: is the label right, or does the policy need a worked example?
- **Mirrored pairs** change from run to run. Each pair runs once, so repeated runs are needed to
  tell a real imbalance from noise.
- **Vague attribution:** Opus sometimes writes "according to the source". Naming the outlet or
  the speaker would read better.
- **Sonnet 5.5 at half the cost:** its balance slips come from keeping one side's critics when
  the source reports only that side, which the policy already says to leave out. Add a worked
  example of that case to the policy, rerun the balance check on both models, and switch to
  Sonnet if it then matches Opus.
