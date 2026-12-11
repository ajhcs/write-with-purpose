# Write with Purpose

Two Codex skills help you draft and revise prose for a specific reader. Both preserve your voice and check what your evidence supports.

| Skill | When to use it |
| --- | --- |
| [write-with-purpose](skills/write-with-purpose/SKILL.md) | Draft from notes, develop an unsettled idea, or make a substantial rewrite. |
| [edit-with-purpose](skills/edit-with-purpose/SKILL.md) | Review a draft, fix a specific problem, or improve the argument, structure, or wording. |

The package includes optional Python helpers for checking declared constraints and applying reproducible file edits. This repository also holds the research toward a broader writing harness, including experiments on document forms and paragraph functions.

**[Download v0.6.0](https://github.com/ajhcs/write-with-purpose/releases/tag/v0.6.0)** · [Release notes](docs/releases/0.6.0.md)

## Install

You can ask Codex to install either skill or both.

```text
Use $skill-installer to install skills/write-with-purpose and
skills/edit-with-purpose from ajhcs/write-with-purpose at tag v0.6.0 into
~/.agents/skills for the current user.
If either is already installed, preserve the old copy before replacing it.
```

Keep one user-wide copy of each skill to avoid competing versions. The optional helpers use only the Python 3 standard library.

## Describe the audience and purpose

Say who will read the piece and what they need to understand or do. Identify any background meant only for the writer. Specify limits, required wording, or a template when they matter.

**Draft a public notice from internal notes**

```text
Use $write-with-purpose to write a two-sentence notice for library members.
Online renewals are unavailable Tuesday from 9 a.m. to noon. Current cards
still work. Members can renew at any branch with a photo ID.
Staff only — the vendor contract comes up for review on Thursday.
```

**Check a proposed edit**

```text
Use $edit-with-purpose to review this sentence for a report to tenants.
“We interviewed 18 of the 60 tenants who signed up, and 12 of those
interviewed preferred a morning visit.” My colleague suggests “Most
tenants prefer a morning visit.” Is that stronger? Give me advice only.
```

**Learn from an edit**

```text
Use $edit-with-purpose to revise this paragraph, then explain one important
choice. Give me a fresh passage to practise the same decision, and let me
attempt it before showing a solution.
```

## What to look for

The library notice should tell members how to renew during the outage and leave out the contract review. The proposed tenant edit overstates the evidence. Twelve of the 18 interviewees preferred mornings. The interviews tell us nothing about the preferences of the other 42 people who signed up.

A correction can be as small as a comma. For a broader revision, compare what the reader can explain before and after the change. In [one essay comparison](skills/write-with-purpose/references/structure-and-purpose.md#compare-passages-in-context), both passages said the writer needed to check the work. Only one explained why working faster made the check more valuable.

If a fact is missing, the skills finish the parts they can support and flag the gap separately. For an independent read, ask a subagent to review the draft against the brief before seeing earlier judgments.

## Work in the author's voice

Cole Lyons's profile draws on an approved article and subsequent author feedback, including a comparison with his posted interoperability response. It favors enough context to follow the thought and examples that develop the argument. Required coverage takes priority over a preference for short illustrative lists. [Cole Lyons's style reference](skills/write-with-purpose/references/cole-lyons-style.md)

For another author, supply their voice instructions and an approved sample when useful. The current brief controls the voice. A sample's structure can help explain a choice without importing its facts or repeating its wording. The [complete approved article](skills/write-with-purpose/references/cole-lyons-patient-safety.md) is preserved as a reference, with its provenance recorded.

## Use the optional helpers

These commands assume a repository checkout and Python 3. Use `python` in place of `python3` if that is how Python 3 is available on your system. Installing the skills does not register an automatic checking or rewriting hook.

### Check a draft

```sh
python3 skills/write-with-purpose/scripts/check_text.py draft.md --source original.md
```

The checker flags exact duplicate paragraphs and explicit unfinished markers. It also compares numeric tokens with the source and inspects simple internal Markdown links. Those observations help locate material to review; matching numbers alone cannot establish that a claim kept its meaning.

For a brief with a 250-word ceiling, save this as `contract.json`:

```json
{"max_words": 250}
```

Then enforce that declared limit:

```sh
python3 skills/write-with-purpose/scripts/check_text.py draft.md --contract contract.json --enforce-contract
```

Contracts can also require exact wording or limit growth relative to the original draft. Counts use whitespace-separated tokens in the raw file, including Markdown and code. The [checker reference](skills/write-with-purpose/references/checks.md) defines the supported contract and counting convention.

By default, exit 0 means the assessment ran, including when it found observations. In enforcement mode, a violated declared constraint returns 1. Invalid input or invocation returns 2. Findings outside the declared contract remain advisory; the helper leaves the draft unchanged.

### Apply or measure file edits

```sh
python3 skills/edit-with-purpose/scripts/edit_locally.py original.txt --plan edits.json --output revised.txt
python3 skills/edit-with-purpose/scripts/edit_locally.py original.txt --compare revised.txt
```

An edit plan binds exact spans to the original file's hash and writes a separate result. The tool refuses to overwrite the source or an existing output. Compare mode measures an already written revision. The [plan schema and worked instructions](skills/edit-with-purpose/references/local-edits.md) explain how to prepare the spans and read the change report.

Neither helper judges whether an argument is sound or whether the author would choose the revision. Those decisions still need a reading of the actual work.

## Research toward a writing harness

The research starts with **Family → Form → Section**: identify the writing's conventions, then examine what each part needs to accomplish. Paragraphs can perform several functions within that structure. A broad label such as “blog post” is insufficient to choose a useful outline or word budget.

The [accepted foundations](docs/writing-harness/accepted-foundations.md) define nine feature groups for describing writing. They also distinguish three kinds of measurement:

| Record | What it tells us |
| --- | --- |
| Observed range | What was measured in a specified collection of examples. |
| Working target | A budget or pattern chosen for the current piece. |
| Declared limit | An actual minimum or maximum set by the author, assignment, or destination. |

An observed median does not become the author's target. Different successful patterns within a form need to remain visible.

The repository contains a proposed twelve-function catalogue and exploratory acquisition work across seventeen forms. The [annotation prototype](experiments/paragraph-functions/README.md) checks supplied source spans and labels against its contract; it does not infer paragraph functions or certify their effectiveness. Form-specific profiles and a complete automated writing runtime remain under development.

The [research and coding index](docs/writing-harness/work-index.md) links the corpus measurements, disagreements and subsequent rule revisions. It also covers the existing datasets and codebooks examined for reuse. Raw full-text corpora remain outside Git; the saved records identify their provenance and local dependencies.

## What the evaluations show

In a [blinded author review](experiments/blind-longform-2026-11-16/review/unblinded-results.md), the alpha.6 writer was preferred in six rated passages, its baseline in three, and the original once. All ten judgments concern passage comparisons, and both rewrite conditions used the writer skill. They do not establish an editor result or a preference for complete rewritten works.

That feedback led to the three reference refinements documented in [alpha.7](docs/releases/0.6.0-alpha.7.md). [Two-Astra review](experiments/author-feedback-debate-2026-11-16/report.md)

The paragraph-coding pilot did not demonstrate better agreement after a rule revision. [Paragraph-coding pilot](experiments/rule-calibration-2026-11-16/report.md)

Earlier [editing evaluations](docs/evaluation.md) and the [grammar-engine investigation](docs/grammar-investigation.md) document their own methods and limitations. The investigated grammar engines are separate experiments, not installed skill dependencies.

## Development

Run the portable suites from the repository root:

```sh
python3 -m unittest discover -s tests -v
python3 -m unittest discover -s experiments/paragraph-functions -p 'test_*.py' -v
python3 -m unittest discover -s experiments/corpus-analysis-2026-11-16/tests -v
python3 -m unittest discover -s experiments/rule-calibration-2026-11-16/analysis -p 'test_*.py' -v
```

The 74 tests cover the helpers and research contracts. CI runs those suites on Linux and Windows.

For prompt changes, try one change at a time on the same briefs with the same model and reasoning settings. Compare the actual drafts for audience, factual support, and compliance with the brief. The examples above give you starting points. See OpenAI's [GPT-6.3 prompting guidance](https://developers.openai.com/api/docs/guides/latest-model?model=gpt-6.3-astra#prompting-best-practices).

The canonical instructions live in `skills/`. Keep the shared author and structure references identical across both skills so either remains independently installable. Research snapshots preserve the rules and outputs used at each stage; make new revisions in the canonical sources and retain the original experimental records.
