# Evidence study project: handoff

Everything done so far on the *Evidence* fact-check project, so it can be picked up in a new Claude Code session (e.g. in VS Code).

## What the project is

A claim-by-claim study of **_Evidence: A Candid Examination of Mormon Beliefs_ by Lex Andersen** (Freedom Ink Press, 2025, ISBN 9798311571951, 469 pp.). Every claim the book makes is sorted into one of three bins, with the book's own sources checked and a written reason for each sort, plus links to the evidence used.

| Bin | Meaning |
|---|---|
| **Wrong** | Contradicted by evidence, or its own cited source doesn't support it |
| **Opinion** | A belief, inference or personal account that can't be verified either way |
| **Worth considering** | The fact or source holds up; a real point even if the conclusion is debatable |

Each source the book cites gets a check status: **Verified**, **Partly matches**, **Not yet checked**, **No source given**, **Personal statement**.

## Files in this folder

| File | What it is |
|---|---|
| `claims-and-sources.md` | First-pass list of every claim in the whole book (all 26 chapters), the sources Lex cites for each, a master source list, uncited claims, and citation/factual errors spotted. Use this as the checklist for the chapters not yet sorted. |
| `site/verdicts.json` | **The data.** All sorted claims so far (34): framing claims F1–F6, Chapter 1 (1.1–1.12), Chapter 2 (2.1–2.16). Also the verdict definitions, source-check definitions, and the section list with `status: sorted/pending`. |
| `site/index.html` | The page. Reads `verdicts.json` and renders it: tally, chapter progress rail, filters (verdict, chapter, search), and a card per claim with a source table and a "Why it's sorted…" dropdown. No build step; plain HTML/JS. |
| `HANDOFF.md` | This file. |

Branch: `ccr-4d2b6628-u20qqg` on `brigham-netizen/training`. Note: that repo is **public** and is otherwise a 100-mile training plan app, so the study site probably belongs in its own repo (see Next steps).

### `verdicts.json` claim shape

```json
{
  "id": "1.4",
  "section": "ch1",
  "page": "16–17",
  "claim": "What Lex claims, in neutral paraphrase",
  "sources": [{ "cite": "What he cites", "check": "verified|partial|unchecked|uncited|personal", "note": "" }],
  "verdict": "wrong|opinion|consider",
  "summary": "One line shown on the card",
  "why": "The reasoning shown in the dropdown",
  "evidence": [{ "title": "", "url": "", "publisher": "" }]
}
```

To add a chapter: append its claims with the right `section` id and set that section's `status` to `"sorted"`. The page picks it up automatically.

## Live page so far

A private claude.ai artifact, "Sorting the Evidence": https://claude.ai/artifact/8YYf2tr55wsWVeJqcEoziq (slug `3d178939-434d-4f29-82af-a5115ab9e7de`). It serves the same `index.html` + `verdicts.json`.

## What Brigham wants next (the "interactive study site")

Turn this into an interactive study site, **one chapter at a time, done like Chapters 1–2**, where Brigham can:

1. **Read** each claim, its sources and the reasoning.
2. **Think about it**: a space per claim (and per chapter) for his own notes/reflections.
3. **Comment** on claims and on the verdict reasoning.
4. **Change the classification** of any claim (Wrong / Opinion / Worth considering), keeping the original proposed verdict visible next to his choice.
5. **Submit his notes from a session** with one button, so Claude can take them and either **respond** (answer questions, push back with evidence, research further) or **log and accept** them (update `verdicts.json` with his reclassifications and notes).

### Hosting decision already made: "Both"

- **Private study app** (where the editing, notes and Submit happen). Inside claude.ai this can use the artifact `db` capability for saved notes and the `comments` capability so a submission notifies Claude. Built locally instead, the simplest version is: notes saved in the browser, and Submit writes a `notes/session-YYYY-MM-DD.json` file (or downloads it) that Claude reads in the next session and processes.
- **Public read-only site at `evidence.brighamredd.com`**, showing only the verdicts Brigham has accepted.
  - Not yet decided: host (Netlify recommended; GitHub Pages or Vercel also work).
  - Brigham has to add one CNAME DNS record wherever brighamredd.com's DNS is managed.
  - A Netlify `_redirects`-style file already sits in the repo root `README.md` (left over from the training app).

Open questions to settle in VS Code:
- Own repo for this (e.g. a new private `evidence-study` repo) rather than the public `training` repo?
- Should the public site show Brigham's notes, or only final verdicts?
- Whose voice is the reasoning written in? So far it's neutral ("Why it's sorted…"), not first person.

## Working rules and preferences established

- **Verdicts are proposals; Brigham makes the final call.** Show both sides where a point is debated.
- **Don't overstate assumptions.** Example: Brigham corrected the Alma 7:10 counterpoint. Jesus quoting Micah in 3 Nephi doesn't mean the Nephites had Micah as scripture, and the brass plates are never described as a complete Old Testament (1 Nephi 5:11–13 only lists the five books of Moses, a Jewish history to Zedekiah, and "prophecies of the holy prophets"). 3 Nephi 26:2 shows Jesus *gave* them Malachi, which they lacked. Apply this standard throughout.
- **Mark any quote not confirmed against the original** as "Not yet checked" or "Partly matches". Never mark it verified on assumption.
- **Copyright:** Brigham does not hold rights to the book. Never commit or publish the full text. Short quotations for commentary are fine.
  - A full-text Markdown conversion was made for private research but is **not** in the repo. Rebuild it locally if needed from the PDF (link below) with `pdftotext -layout`.
  - Four spots are scrambled in the PDF's own text layer and need hand fixes: p. 152, p. 168, p. 334, p. 341.
- The book's own claim that "every source is LDS Church approved" is false (it cites Unger's, McNair, Luckenbill, Na'aman, a Qur'an pamphlet), so source-check every chapter.

Book PDF (author's download link): https://cdn.beacons.ai/user_content/D5yYNm5Z8GSTZ6sx0yDtCPy8C263/store_files/49eb245f-9917-4bff-a48f-75ce87cfd0a4__0678648f-0f2c-4357-9e7c-2b3af1fa42d7.pdf?t=1787241221094

## Progress

| Section | Status | Wrong | Opinion | Worth considering |
|---|---|---|---|---|
| Preface & Introduction (F1–F6) | Sorted | 1 | 5 | 0 |
| Ch. 1 The Most Correct Book (1.1–1.12) | Sorted | 2 | 2 | 8 |
| Ch. 2 Origins of the Book of Mormon (2.1–2.16) | Sorted | 2 | 5 | 9 |
| Ch. 3 – Ch. 26 | Pending | | | |

### Key calls made so far (in case Brigham wants to revisit)

- **F4 "every source LDS-approved"**: Wrong. The book's own reference list contradicts it.
- **1.3 "Church teaches an error-free text"**: Wrong. The title page says "if there are faults they are the mistakes of men", and Joseph Smith made about 1,000 changes for the 1837 edition.
- **1.4 Alma 7:10 "at Jerusalem"**: Wrong as presented.
  - The verse says "the land of" Jerusalem, and Amarna letter EA 290 places Bethlehem in the land of Jerusalem.
  - The counterpoint is included and refined per Brigham's correction above.
  - Brigham may want "Worth considering" here instead.
- **1.5 2 Nephi 12:9 added "not"**: Worth considering. The change is real; whether it's an error is debated.
- **2.11 Malachi not on the brass plates**: Wrong as an inconsistency. 3 Nephi 26:2 says Jesus supplied it.
- **2.12–2.14 KJV dependence and italics**: Worth considering. This is the book's strongest material so far.
- **2.16 Skousen's "creative translation"**: Wrong. Lex reverses Skousen's meaning; Skousen argues word-for-word revelation ("tight control").

### Quotes still to confirm against originals

- Jeffrey R. Holland, "True or False" (New Era, June 1995): "rises **and** falls" vs. "rises **or** falls".
- Anthony Sweat, *Mormons: An Open Book*, pp. 115–116.
- Skousen, BYU Studies 51:4 (2012), pp. 116–117 conclusion.
- Holland's "far greater miracle" sentence. Only the "out of whole cloth" argument has been found, in his Oct. 2009 talk "Safety for the Soul".
- Skousen, *The Earliest Text*, intro, p. xxi: the counts of 36 and 58 King James quotations.

## Next steps (suggested order)

1. Decide repo and hosting (open questions above).
2. Add the study features to `index.html`:
   - per-claim and per-chapter note fields
   - a verdict override that shows original vs. Brigham's choice
   - per-claim comments
   - an "unreviewed / reviewed / accepted" state per claim
   - a **Submit session** button that bundles everything changed since the last submit
3. Define the submission format, e.g. `notes/session-<date>.json` with `{claimId, myVerdict, note, comment, questionsForClaude}`. Add a workflow where Claude reads a submission, replies per claim, and on acceptance merges into `verdicts.json`.
4. Continue sorting **Chapter 3 (polygamy contradictions)**, then Ch. 4–26, using `claims-and-sources.md` as the checklist and the same research standard (real sources, links, both sides).
5. Publish the public read-only build to `evidence.brighamredd.com` once a host is picked and the CNAME is added.
