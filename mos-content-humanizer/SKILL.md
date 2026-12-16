---
name: mos-content-humanizer
description: "MarketingOS humanizer: makes AI-sounding copy read as human-written in the brand's own voice, without changing what it says. Use it as the QA pass on copy that didn't come through mos-copywriting or mos-content-writer: a freelancer's draft, an old page, ChatGPT output, something the user wrote. Saves a humanized copy beside the original. Also runs automatically inside mos-content-writer, mos-content-brief and mos-content-best-x-for-y. Built on blader/humanizer (MIT) plus digests of Wikipedia's 'Signs of AI writing' and the StoryScope research. Triggers: 'humanize this', 'humanize this content', 'make this sound human', 'remove the AI tells', 'run the humanizer', 'this sounds like AI, fix it'. NOT FOR audit-only questions ('is this AI slop?') or full pre-publish QA ('is this ready to ship?'): those go to mos-proofread. NOT FOR general text outside a MarketingOS brain (use humanizer)."
---

# mos-content-humanizer

A MarketingOS wrapper around [Humanizer](https://github.com/blader/humanizer). The pattern
catalogue and method are upstream's, kept verbatim in
[`references/humanizer.md`](references/humanizer.md). This page only adds what brand content
needs on top of it.

## Before you start: paths

This skill reads one shared file from the pack's `_shared/` folder, which sits next to this skill
folder in the mos-content-skills repo. `setup.sh` links only the skill folders into
`~/.claude/skills/`, so resolve the real path first and use `$SKILL/../_shared/...`:

```bash
SKILL="$(cd "$(dirname "$(readlink -f ~/.claude/skills/mos-content-humanizer/SKILL.md)")" && pwd)"
```

`~/.claude/skills/_shared` is a different folder from another pack. Never read from it. When a
calling skill runs this one in embedded mode, it resolves this skill's folder the same way.

## Find the brain first

The working context is the MarketingOS brain the user is in. Resolve its root, brand voice and
audience the way `$SKILL/../_shared/brain-context.md` describes: the git
root (it holds `.mos/config.yaml` when it is a brain), then `.mos/config.yaml`, the brain's
`CLAUDE.md`, and its `business/` and `reference/` folders when they exist. Never assume a folder
is there. When no voice file turns up and a brand is in play, ask the user for a writing sample
or a short description of the voice before rewriting.

## Read before editing

Three references, three levels. Read all three in full on every run:

1. [`references/humanizer.md`](references/humanizer.md): **sentence level.** The patterns and
   the method. This drives the rewrite.
2. [`references/wikipedia-signs-of-ai-writing.md`](references/wikipedia-signs-of-ai-writing.md):
   **page level.** The regress-to-the-mean test ("could this sentence sit unchanged on a
   competitor's page?") plus web-only checks: chatbot citation residue, `utm_source=chatgpt.com`,
   placeholders, sources that do not hold up, Markdown leaking into the CMS.
3. [`references/storyscope-narrative-tells.md`](references/storyscope-narrative-tells.md):
   **structure level.** How AI builds a piece (spelt-out lessons, tidy single-track sections,
   flat even pacing, Claude's own fingerprint). Word-level cleanup cannot fix these; restructure.

Work top-down when rewriting: structure first (3), then page (2), then sentences (1), so you do
not polish sentences you are about to cut.

Pinned version and update steps: [`UPSTREAM.md`](UPSTREAM.md).

## Precedence

Humanizer is written for any prose. Brand content has contracts it must not break, so these win
over the upstream patterns wherever they collide:

1. **The brain's own rules.** The brain's `CLAUDE.md`, `.mos/config.yaml` and whatever voice or
   tone file lives in its `business/` or `reference/` folder. That voice is the "writing sample"
   upstream's *Voice* section talks about; match it.
2. **The brief.** With no brief, treat the original copy as the brief: its headings, links, figures,
   offer and CTA stay, and any heading you'd change goes in the report. Strip AI tracking tags such
   as `utm_source=chatgpt.com` from links; leave the rest of the link alone. Never rewrite headings the brief dictates, the focus keyword and its
   exact-match variants, internal and external links (anchor text included), cited figures, FAQ
   questions, CTAs, or the brief tables at the top of a draft. In a brief, never touch keyword
   data, figures, SERP-dictated headings, URLs or anchors; humanize only the copy the brief
   drafts (title tag, meta description, sample intro, FAQ answers, CTA), and recheck character
   limits afterwards.
3. **Compliance text stays verbatim.** Disclaimers, regulatory wording, claims a legal or
   compliance review approved, and any banned-claims list the brain keeps.
4. **House formatting.** Australian English unless the brain says otherwise; `[IMAGE: ...]`
   markers kept; the article's heading style as the writing skill sets it. Upstream's bold,
   title-case heading and curly-quote patterns apply to body prose only, never to structure the
   brief or house style requires.
5. **Upstream patterns.** Everything else. Zero em dashes is already the house rule; keep it.

**Never add a fact.** Upstream's "How to edit", step 2, lets you add a fact you know to be true even
when the draft doesn't mention it. Don't: no new stats, names, dates, quotes or brand claims. If a
sentence needs a detail you lack, simplify it or flag `[Needs brand detail: ...]`.

**Claims already in the draft.** Empty praise can go. Any other claim the brief and brand files don't
support stays in, and goes on a list for the user to decide. When a figure or finding hangs on unnamed
"studies" or "experts", cut the phrase and put `[Needs source]` after the claim. Without that marker,
the edit would turn a vague claim into a flat one.

### Sales copy: keep what sells

Landing pages, emails, ads and posts do some things on purpose that match an upstream pattern. Keep:

- **An objection and its answer** (§5), when real readers raise it
- **A contrast** (§1) that corrects something readers believe, or says who the offer is not for
- **The offer, price, deadline, guarantee, CTA and P.S.** (§2, §16)
- **Three items** (§6) that are all real parts of the offer
- **Testimonials and named sources** (§17), word for word
- **Results and earnings disclaimers** (§9)

In scripts read aloud, repetition, fragments and self-answered questions are deliberate. Leave
§2, §4, §6, §7 and §8 alone there unless the line is an empty slogan.

## Modes

| How it was called | What to do |
|---|---|
| **Embedded:** mos-content-brief, mos-content-best-x-for-y or mos-content-writer runs it | Edit the body prose of the draft file in place. Return a 3 to 6 line summary of the patterns removed. No other output |
| **QA:** the user hands over a file or page that already exists | Follow the QA pass below. Never change the original |
| **Pasted text** | Run the QA pass, then return the finished copy and the summary in the reply. Save only if asked |

### The QA pass

For copy that didn't come through our writers, so nothing about it has been checked.

1. **Has it been done already?** A `humanizer:` line at the top of a file means `mos-copywriting` ran
   this pass, and a name ending in `-humanized` means this skill did. If the text hasn't changed since, say so and offer `mos-proofread` instead.
2. **Load the voice and audience** (see "Find the brain first"). Judge against the brand's voice, not
   the draft's.
3. **Read the whole piece, then edit** structure first, sentences last. Leave lines that already
   work alone. Don't polish every paragraph to the same finish.
4. **Compare with the original.** Every number, name, price, quote, link, supported claim and CTA is
   still there and means the same thing.
5. **Save** beside the original as `<name>-humanized.md`, then run the linter below on that file.
6. **Report** in a few lines: the path, the main patterns removed, and any unsupported claims the
   user needs to check. Don't score it, and don't say AI wrote it. You can't know.

## After a pass

Re-run the deterministic linter from the `mos-copywriting` skill so a rewrite never ships a new
tell:

```bash
bun ~/.claude/skills/mos-copywriting/Tools/lint-copy.ts <file> --surface generic --body-only
```

Exit 1 means fix and re-run. If `bun` or the linter is not installed, say so and check em dashes,
ellipses, stacked triads, hype words and filler phrases by eye. The linter and Humanizer overlap
on purpose: the linter catches mechanical tells in code, Humanizer handles the structural ones
(staging, closers, triads at paragraph scale, wrong-reader replies) that need judgement.

For a full pre-publish review after humanizing (strategy, structure, clarity, cut, voice,
mechanics), hand the draft to `mos-proofread`.
