# Keeping the Projects current

A Claude Project is only as good as the files in its knowledge. This page says what to update, when, and how to keep old work from leaking into new drafts.

## The one rule

Change `company/fact-sheet.md` first. Every Project reads its numbers from there. Then re-upload it to each Project that lists it in its knowledge checklist.

## When numbers change

| What changed | Update these | Then run |
|---|---|---|
| A fiscal year closed | Fact sheet tables and key facts; Assumptions sheet in `model-template.xlsx` | `prompts/01-update-with-new-numbers.md` in Business Plan, Pitch Deck and Teaser |
| A quarter closed while raising | Add a "Latest quarter" table to the fact sheet. Do not overwrite annual actuals. | `prompts/04-refresh-deck-after-quarter.md` |
| Raise amount or use of funds | Fact sheet "The planned raise"; Assumptions rows 29 to 34 | `prompts/01-update-with-new-numbers.md` in Pitch Deck and Teaser |
| A new product or price | Fact sheet "What we sell" | `prompts/03-plan-to-website-copy.md` for the affected page |
| Voice or format rules | `docs/style-guide.md` | Re-upload to every Project. No prompt needed. |
| Something moves from "Not approved" to approved | Move it into the right fact sheet section | Re-upload the fact sheet |

Re-uploading means removing the old file from the Project's knowledge and adding the new one. Two versions of the fact sheet in one Project will confuse Claude.

## Past examples

Past documents teach Claude your format. Old numbers inside them are the main risk.

- Name each example with date and status: `2026-10_teaser_FINAL.md`, `2025-09_business-plan_SUPERSEDED.pdf`.
- Keep at most two examples per document type in a Project: the latest final and, if useful, one older one.
- Upload only approved finals. A draft you never sent will be copied as if it were house style.
- The instructions tell Claude to take format from examples and numbers from the fact sheet. Do not remove that line.
- Keep everything you retire in an `archive/` folder outside Claude so you have the history.

## Versioning this kit

- Keep the kit in a git repository or a shared folder with dated copies.
- When you change an `instructions.md`, paste the new text into the Project the same day. Note the date at the top of the file.
- Change one thing at a time, then test it with a prompt you have used before, so you can see what the change did.

## Monthly 15-minute review

Put this on the calendar for the first Monday of each month.

1. **Fact sheet (5 min).** Is every number still right? Is the "Last updated" date current? Has anything in "Not approved" been decided?
2. **Knowledge (5 min).** Open each Project. Is the fact sheet the latest copy? Any stale drafts or duplicates? Remove them.
3. **Spot check (5 min).** In one Project, run `prompts/05-check-against-fact-sheet.md` on the last document you sent. Fix the instructions if it finds a problem that Claude should have caught.

Rotate the spot check across Projects so each one is checked at least once a quarter.
