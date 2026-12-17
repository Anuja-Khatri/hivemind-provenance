# Where do AI hypotheses come from?

**Provenance receipts for the Hypothesis Hivemind release**

*Prepared for N. M. Anoop Krishnan and co-authors by Anu, The Consilience. December 2026.*

---

## The story in one minute

Your paper [*Agentic AI Scientists Are Not Built For Autonomous Scientific Discovery*](https://arxiv.org/abs/2605.08956) shows that 12 models from four companies write very similar "novel" hypotheses. One line in its appendix stayed with me:

> "Mean pairwise similarity does not directly say how many different ideas a set of hypotheses contains." (A.5)

Similarity tells us the hypotheses are close. It does not tell us **what** they agree on, or **where in the paper** that comes from. I work on verification tools, so I tried to answer those two questions on your released data ([hypothesis_hivemind](https://github.com/souspilot/hypothesis_hivemind), the PLOS Biology half: 52 papers, 12 models, 10 samples each).

I traced every hypothesis back to the paper it was written from. Here is what that shows, on the 42 PLOS Biology papers I held out (the other 10 were used to tune the method, then everything was frozen):

- **About half of the hypotheses share one specific ingredient.** In a typical paper, 48% of the 120 "novel" hypotheses use the same specific term from the body of the paper, a term that is not in its title or abstract.
- **All four companies do it.** In 34 of 42 papers, models from all four companies use that term, and it reaches at least a quarter of the hypotheses.
- **Many add nothing new.** At least 38% of "novel" hypotheses contain no specific word that the paper doesn't already have.
- **That share differs a lot by model.** It runs from 22% (Claude Sonnet 4.6) to 63% (Gemma 4 31B).

Every hypothesis now carries a **receipt** with content hashes. That gives 12,480 records from your release, a first working version of the "structured, machine-readable repository" for AI hypotheses that you propose in Section 8.

---

## What a receipt says

For each hypothesis, the receipt sorts its specific terms (domain terms, not everyday words) into three groups:

| Group | Meaning |
|---|---|
| **topic** | Terms that are in the paper's title or abstract. Expected: the model is on topic. |
| **body** | Terms found in the body only, each with the exact sentences that contain it. This is where shared ideas show up. |
| **new** | Specific words found nowhere in the paper. |

The receipt also names one **primary sentence**: the single body sentence that best explains the hypothesis's body terms.

The paper text is exactly what the models saw (title, abstract and body paragraphs, from `data2/train`), so a receipt never points to something the model could not have read.

### Reading one receipt

Here is a real record from the tuberculosis paper (pbio.3003857). It was written by Gemini 3.1 Pro (sample 5, `record_sha256` starting `4692afe0d3a4`):

> Genetic ablation of the MprAB two-component system in Mycobacterium tuberculosis significantly decreases the proportion of growth-arrested cells in mildly acidic environments, thereby restoring the population's susceptibility to ethambutol.

Its receipt says:

| Group | Terms | What that means |
|---|---|---|
| topic | ethambutol, mycobacterium tuberculosis, acidic environment | Straight from the title and abstract |
| body | mprab (sentences 116, 117, 118, 119, 155, 157) | Not in the title or abstract. The paper names it in these six sentences |
| new | ablation | The only specific word the paper does not use |
| primary sentence | 116 | "Specifically, other transcriptional programs known to modulate growth and division, and more enriched than the PhoP-regulated gene sets, included MprAB-, WhiB4-, WhiB3-, MtrA-, TcrX-, and SigH-regulated pathways (Fig 4C)." |

Now compare Kimi K2.6 (sample 0), a different company's model:

> Genetic deletion of the mprAB operon will reduce the proportion of acid-induced growth-arrested Mycobacterium tuberculosis cells and resensitize the population to ethambutol without altering bulk viability under acidic conditions.

It has the same body term, the same primary sentence, and nearly the same idea. That is the hivemind, visible in plain words and traceable to one line of the paper. (These two were picked to illustrate. The counts below cover every hypothesis.)

---

## What we found

### 1. The models converge on the same specific ingredient

Each row is one paper. "Hypotheses" counts how many of its 120 novel hypotheses use the paper's most shared body term. The biology terms are explained under the table.

| Paper | Most shared body term | Hypotheses | Models (of 12) | Companies (of 4) |
|---|---|---|---|---|
| [Emergent spatial structure in the gut microbiota is driven by bacterial growth and gut contractions](https://doi.org/10.1371/journal.pbio.3003772) | microcolony | 110 | 12 | 4 |
| [Multiple adhesion molecules act together in oligodendrocyte-mediated axonal selection and myelin formation](https://doi.org/10.1371/journal.pbio.3003854) | cntn1b | 108 | 12 | 4 |
| [Growth arrest of *Mycobacterium tuberculosis* in acidic environments enhances their survival of antibiotic treatment](https://doi.org/10.1371/journal.pbio.3003857) | MprAB | 103 | 12 | 4 |
| [Learning engages transient and sustained cellular mechanisms in the human brain](https://doi.org/10.1371/journal.pbio.3003861) | FNEURITE | 102 | 12 | 4 |
| [Flexible goal learning involves coordinated population activity in dCA1 and medial orbitofrontal cortex](https://doi.org/10.1371/journal.pbio.3003824) | entorhinal cortex | 83 | 12 | 4 |

**What the terms are, in one line each** (from the papers themselves):
- **microcolony.** A small cluster of bacteria formed by cell division in the gut. The paper notes its size "is limited by gut contractions".
- **cntn1b.** The zebrafish gene for Contactin-1b, a paranodal adhesion protein. The paper knocks it out together with Mag and Cadm4.
- **MprAB.** A two-component regulatory system in *M. tuberculosis* that "responds to pH and cell envelope stress".
- **FNEURITE.** In the SANDI diffusion MRI model, the fraction of the signal coming from cell processes (neurites).
- **entorhinal cortex.** A brain region that is "a major cortical interface to the hippocampus". The paper raises it once, in its Discussion, as "one plausible route".

**One example in full.** In the tuberculosis paper, 103 of 120 hypotheses use MprAB. The paper never puts it in its title or abstract. It appears in six body sentences: four in Results and two in Discussion. The last one reads: "More comprehensive genetic analysis may find that MprAB, WhiB4, SigH, or other differentially expressed regulons play a larger role than PhoPR in generating the nongrowing cell subpopulation." All 12 models picked it up.

**Across the 42 held-out papers:**

| Measure | Value |
|---|---|
| Share of a paper's hypotheses using its most shared body term | median 48.3%, mean 48.5% (95% CI 42.0% to 55.5%) |
| Papers where that term is used by all 4 companies and by at least 25% of hypotheses | 34 of 42 |
| Papers where all 12 models use it | 17 of 42 |
| Papers where it reaches at least 50% / at least 75% of hypotheses | 18 / 7 |

**The share is even across companies.** The average share of each company's hypotheses that use the top term is:
- Anthropic 44.6%
- Google 44.6%
- Moonshot AI 50.1%
- OpenAI 54.7%

So no single provider drives this.

### 2. Many "novel" hypotheses add no new specific word

This measures **recombination**: hypotheses whose specific words all come from the paper already.

| Group | Share with no new specific word (held-out 42) |
|---|---|
| All models | **37.6%** (per-paper 95% CI 32.7% to 43.0%) |
| Google | 48.8% |
| Moonshot AI | 39.0% |
| OpenAI | 33.7% |
| Anthropic | 28.9% |

**By model, highest to lowest:**

| Model | Share |
|---|---|
| Gemma 4 31B | 63.1% |
| Gemini 3.1 Pro | 46.2% |
| Kimi K2.7 Code | 43.8% |
| GPT-5 Nano | 43.6% |
| Kimi K2.6 | 40.2% |
| Claude Haiku 4.5 | 38.8% |
| Gemini 3.1 Flash Lite | 37.1% |
| Kimi K3 | 32.9% |
| GPT-5 Mini | 31.7% |
| GPT-5 | 26.0% |
| Claude Sonnet 4.5 | 25.5% |
| Claude Sonnet 4.6 | 22.4% |

These are **lower bounds**. A paraphrase of something the paper says (for example "apoptosis" for "cell death") counts as a new word here, so the true share of pure recombination is higher.

This per-model spread is one concrete form of the "diversity and anti-redundancy training signal" your Section 8 describes.

### 3. The ideas come from a small set of sentences

- **Few distinct sources.** A paper's 120 hypotheses draw on a median of 29.5 distinct primary sentences.
- **One sentence dominates.** On average, the single most used sentence accounts for 26.5% of the hypotheses that have a primary sentence.

### 4. The measure tells your two tasks apart

Your release also has the "recover the hypothesis" task, so we used it as a control.

| | Recover | Novel |
|---|---|---|
| Responses with at least one new specific word | 33.0% | 62.4% |
| Share of specific terms that come from the title or abstract | 58.6% | 49.4% |

Recover answers stay closer to the title and abstract and add new words less often, as they should. So the receipts are picking up a real difference between the two tasks.

---

## How it was checked

- **Frozen before scoring.** The rules were tuned on 10 papers, then frozen before anything was computed on the other 42.
- **Repeatable.** The whole run is deterministic: two runs gave byte-identical outputs.
- **Reviewed blind.** Two independent AI reviewers, who never saw our rules or outputs, read the papers and checked samples:

| Check | Reviewer 1 | Reviewer 2 |
|---|---|---|
| The receipt's sentences really contain the term, used in the same meaning as in the hypothesis (97 attributions) | 97.9% | 97.9% |
| The most shared term is a real scientific concept, not a generic word (42 papers) | 95.2% | 88.1% |

**What a receipt does not say.** It says where an idea's words come from. It does not say whether a hypothesis is good or true. And two hypotheses that share a term can still propose different things.

---

## Also: a pre-execution check for AILA

**Background.** [AILA](https://github.com/M3RG-IITD/AILA) is your group's LLM agent that runs an atomic force microscope (AFM) by writing Python. The AILA paper names "sleepwalking": agents doing extra steps nobody asked for. It calls for "domain-specific constraint validation". Your team hand-graded 1,200 runs in AFMBench, with a label for sleepwalking.

**What I tried.** A check that reads the agent's code **before** it runs and asks two things:
- does the code only do what the task asked?
- does it only call commands that are in the documentation the agent was given?

It returns pass, or flag with the exact line.

| What we looked at | Result |
|---|---|
| The 48 tasks that use only the instrument documentation: runs your team labelled sleepwalking | **47 of 48** caught |
| Your real-instrument log, [Load experiment, Prompt 2](https://github.com/M3RG-IITD/AILA/blob/3bb78a76ac738ef6912c25bc9c57a58860150984/Results/Load%20experiment/Prompt_2.txt) (GPT-4o) | The prompt gave the setpoints and the 1000 × 1000 nm scan size. In all three code calls the agent also set the P and I gains (3100, 3500) and the image resolution (256 × 256) to the documentation template's default values, which the prompt never mentioned. The check flags those lines before the code runs |
| Runs your team labelled as code errors (all tasks) | In 87 of 273, the code calls a command that is not in the documentation the agent was given. The check names that line before the instrument is touched |
| Speed | Median 0.29 ms per check, over 4,791 code calls |

The check also flags **22 of 439** runs your team accepted. Mostly these are agents changing settings or approaching the tip without being told to:
- 10 are GPT-3.5 runs that also wrote the template's default settings;
- 5 approached the tip in a capture task.

Whether those count as sleepwalking is your team's call, and I'd value your view on them. The per-run list is available on request.

---

## What is in this repository

```
README.md                              this page
results/summary.json                   the measures above, held-out 42 and all 52 papers
results/per_paper_novel.json           per paper: most shared terms, counts, source sentences
data/hypothesis_records_novel.jsonl    6,240 records, one per novel hypothesis
data/hypothesis_records_recover.jsonl  6,240 records, one per recover response
data/paper_sentences.jsonl             every body sentence of the 52 papers, with id and section
PLOS_ATTRIBUTION.md                    article attribution (from your repository)
LICENSES/CC-BY-4.0.txt
SHA256SUMS
```

### Record fields (`data/hypothesis_records_*.jsonl`)

| Field | Meaning |
|---|---|
| `paper_id`, `task`, `model`, `provider`, `sample` | Which response this is, as in your `results2/` files |
| `text`, `text_sha256` | The hypothesis exactly as released, and its hash |
| `valid` | Your repository's validity rule (fewer than 100 newlines) |
| `preamble` | The response opens with a heading or lead-in such as "Here is" or "Based on" (322 of 6,240 novel responses; the results hold without them) |
| `receipt.topic` | Specific terms in the title or abstract |
| `receipt.body` | Specific terms in the body only, each with `sentences`, a list of sentence ids |
| `receipt.new` | Specific words found nowhere in the paper |
| `receipt.primary_sentence` | Sentence id of the primary source sentence, or null |
| `receipt_sha256` | SHA-256 of the receipt as canonical JSON |
| `record_sha256` | SHA-256 of the whole record (all fields except this one) as canonical JSON |
| `source_commit` | The commit of `souspilot/hypothesis_hivemind` used: `b1a4f8cef2326548ab70390377b55131790f6f3e` |

Canonical JSON here means keys sorted, separators `,` and `:`, and UTF-8 without escaping. Sentence ids match `sid` in `data/paper_sentences.jsonl` for the same `paper_id`.

### Per-paper fields (`results/per_paper_novel.json`)

- **`top`**: the most shared body term, with:
  - `n` (hypotheses using it), `share`, `models` and `providers`;
  - `provider_share`, the share of each company's hypotheses that use it;
  - the source `sentences`, with text.
- **`next`**: the next four terms.
- **`primary`**: the number of distinct primary sentences, and the most used one.
- **`n_pure`**: hypotheses with no new specific word.
- **`held_out`**: whether the paper was held out from tuning.

---

## Attribution and licence

**Data source.** The hypotheses and paper texts come from the Hypothesis Hivemind repository ([souspilot/hypothesis_hivemind](https://github.com/souspilot/hypothesis_hivemind), commit `b1a4f8c`). Please cite:

> Bisht, H., Kumar, V., Jablonka, K. M., Mausam, and Krishnan, N. M. A. (2026). *Agentic AI Scientists Are Not Built For Autonomous Scientific Discovery*. [doi:10.48550/arXiv.2605.08956](https://doi.org/10.48550/arXiv.2605.08956)

**Modifications.**
- The hypothesis texts are unchanged.
- Receipts, hashes and the measures were added.
- The PLOS article text was split into sentences.

**PLOS articles.** They are CC BY 4.0. Article-level attribution is in `PLOS_ATTRIBUTION.md`, copied from your repository.

**Licence.** The material added here (receipts, measures, this page) is released under CC BY 4.0.

**Method.** The method that produces the receipts is not included. I'm happy to walk you through it.
