# Check any draft against the fact sheet

**Use in:** Any Project.
**When:** Before anything leaves the building. Works on drafts from Claude, a writer or yourself.

---

```
Check this draft against fact-sheet.md and style-guide.md. Do not rewrite it.

[paste draft]

Return three tables:
1. Numbers: every number in the draft, where it appears, the fact sheet value,
   and "Match", "Mismatch" or "Not on fact sheet".
2. Names and confidential items: customer names, founder names, valuation,
   forecasts beyond FY2026, or anything in the fact sheet's "Not approved"
   list.
3. Style: em dashes, avoid-list words, sentences over 25 words.
End with a one-line verdict: "Ready to send" or "Fix first: [count] items".
```
