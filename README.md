# Claude Projects starter kit

Reference build, written December 2026. A starter kit for setting up Claude Projects so a small business's documents start from its past work and come out in its own format, with the right numbers every time.

## The problem

Most small businesses use Claude one chat at a time. Each new plan, deck or web page starts from a blank page, numbers drift between documents, and the house style depends on who wrote the prompt. A small set of Projects, one source of truth for the numbers and a few reusable prompts fix that.

> The business in this kit, Copperfinch Coffee Roasters, is fictional. All names and numbers are invented, and any resemblance to a real business is coincidental.

## What you get in 2 minutes

- **Five ready-to-paste Projects:** business plan, financial model, pitch deck, investor teaser and website copy. Each has custom instructions and a list of files to upload.
- **One source of truth.** `company/fact-sheet.md` holds every approved number. Every Project checks against it, and none may invent a figure. Missing numbers come back as `[NEED: ...]` with a question.
- **A working financial model.** `model-template.xlsx` with live formulas: change an input on the Assumptions sheet and Revenue, P&L and Use of Funds update.
- **Seven reusable prompts** for the jobs that repeat: update with new numbers, notes to teaser, plan to website copy, refresh after a quarter, check a draft, cut to one page.
- **A before and after.** Messy founder notes in `examples/before-founder-notes.md` become the finished one-page teaser in `examples/after-teaser.md`, with conflicts flagged for the owner.
- **Upkeep built in.** `docs/maintenance.md` covers what to update when numbers change and a monthly 15-minute review.

## Use it in 10 minutes

1. **Edit the fact sheet.** Replace the Copperfinch facts in `company/fact-sheet.md` with your own, or keep them to try the kit first.
2. **Create a Claude Project** for each folder in `projects/`. Name them "Business Plan", "Financial Model", "Pitch Deck", "Teaser" and "Website Copy".
3. **Paste the instructions.** Open each folder's `instructions.md`, copy everything below the line, and paste it into that Project's custom instructions.
4. **Upload the knowledge.** Add the files listed in that folder's `knowledge-checklist.md`. Every Project gets `fact-sheet.md` and `style-guide.md`. Add one or two of your own past finished documents of that type.
5. **Try a prompt.** In the Teaser Project, paste `prompts/02-plan-to-teaser.md` with the notes from `examples/before-founder-notes.md`. Compare your result with `examples/after-teaser.md`.
6. **Check it.** Run `prompts/05-check-against-fact-sheet.md` on the draft before you send anything.

## Layout

```
claude-projects-starter-kit/
  README.md
  company/
    fact-sheet.md              single source of truth for every number
  projects/
    business-plan/             instructions.md, knowledge-checklist.md
    financial-model/           instructions.md, knowledge-checklist.md, model-template.xlsx
    pitch-deck/                instructions.md, knowledge-checklist.md, deck-outline.md
    teaser/                    instructions.md, knowledge-checklist.md, teaser-template.md
    website-copy/              instructions.md, knowledge-checklist.md
  prompts/                     7 reusable prompts
  examples/
    before-founder-notes.md    raw notes, typos included
    after-teaser.md            finished one-page teaser
    how-it-was-made.md         the setup and prompt used, in 5 lines
  docs/
    style-guide.md             voice, names, number format, lengths
    maintenance.md             keeping Projects current
  LICENSE                      MIT
```

## How the pieces fit

- **Instructions** set the role, audience, required structure and the rule to ask rather than guess.
- **Knowledge** gives Claude your facts (fact sheet), your voice (style guide) and your format (past finished examples).
- **Prompts** are the repeat jobs, written once so they come out the same way each time.
- Every instructions file ends with a self-check list Claude runs before it answers.

## Checks

There's no code to test, so the checks are on the content:
- Every number in every file was cross-checked against `company/fact-sheet.md`.
- The financial model was recalculated in LibreOffice and its results match the fact sheet.
- Each instructions file ends with a self-check list that Claude runs before it answers.

## Limits

- The example teaser was written by following the kit's instructions and template, not captured from a live Claude Project run. Your first run will differ in wording.
- The business and all numbers are fictional.
- Claude Projects features and limits change over time. Check current file and instruction limits before loading a large knowledge base.

## Adapting this to your business

1. Rewrite `company/fact-sheet.md`. Keep the "Not approved for use" section. It is what stops Claude from stating open items as facts.
2. Rewrite `docs/style-guide.md` with your words to avoid, number format and document lengths.
3. In each `instructions.md`, replace the company name, audience and required structure. Keep the source order, the missing-number rule and the self-check.
4. Change the Assumptions sheet in `model-template.xlsx` to your revenue drivers. Keep inputs on one sheet and formulas everywhere else.
5. Drop Projects you do not need, or copy a folder to add one (for example a grant application or a lender update).
6. Replace the example with one of your own before and afters. It is the fastest way to show Claude what "done" looks like.

## License

MIT. See `LICENSE`.
