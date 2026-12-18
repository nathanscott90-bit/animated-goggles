---
name: "report-polish"
description: "Check any claim report to Insurers for contradictions, inconsistencies, unqualified statements and repetition, settle the open points with Nathan through multiple-choice questions, stage the fixes as suggestion cards, then sweep the formatting."
---

## When to use
Use when Nathan asks to check, QA, polish, tidy or sense-check a claim report to Insurers (immediate advice, preliminary, further or final report). Trigger phrases include "check report for inconsistencies", "polish this report", "QA the report", "formatting sweep".

Not for writing new sections (prelim-finalise) or emails and letters (adjuster-correspondence).

## Inputs
- The open report in Word.
- Nathan's answers to the decision questions in step 3.

## Goal
The report has no contradictions or mismatched figures, and every statement is qualified or sourced. Each point is made once, with one term per concept throughout. The reserve tables are complete and add up, and the formatting is consistent. Nathan has a short list of what was left for his final review.

## Steps

### 1. Load the style rules and read the report
Call `read_skill` on `how-i-write` and apply its rules throughout, including qualified statements, consistent terms, no colons or semi-colons, sentences of 25 words or fewer, and the table style. Read the whole report, including the front table and the reserve tables.
**Done when:** You have the full text, including table cells.

### 2. Review and report the findings (no edits yet)
Check for each of the following.
- **Contradictions:**
  - The report date vs the visit date vs the date in the file name.
  - Front table entries vs the body. Typical ones are the date of incident, co-insured vs interests noted on the schedule, and "see body of report" where the body has no such section.
  - Statements of fact vs later "we must establish" points.
  - Site observations vs expert recommendations.
- **Inconsistencies:**
  - Reserve arithmetic. Gross less excess must equal net, and the totals must add up.
  - The front reserve table must match the body reserve table.
  - Blank or "£" placeholder cells.
  - Typos in figures.
  - Currency format, which should be £x,xxx.00.
  - Varying terms for one thing, for example Insurers/Underwriters/Principals, estimate/quotation, suspect/accused, or inspected vs instructed to inspect.
- **Unqualified or unsourced statements:**
  - Facts or opinions with no source or hedge.
  - Allegations stated as fact.
  - Broken or incomplete sentences.
- **Repetition:**
  - The same policy point, inspection, figure or action appearing in more than one section.
  - Repeated words within a sentence.
- **Style rule breaches:**
  - Colons, semi-colons, em dashes, lists, missing full stops.
  - Sentences over 25 words.
  - Headings whose content doesn't fit them.

Report the findings in chat as short bullets grouped under these five headings, with a citation chip for each location. End by saying which facts or figures you need from Nathan.
**Done when:** The findings are in chat and the document is untouched.

### 3. Get decisions as multiple-choice cards
Use `ask_user_question` for every fact or figure you can't settle from the document, such as dates, reserve figures, excess position, co-insured status, fraud wording, and which single term to use. Ask up to 4 questions per round, each with 2 to 3 concrete options that say exactly what will change. Run a second round if needed. Ask the most important questions first.
**Rule:** Never guess a fact, figure or date. If an answer is ambiguous (for example a typed-in code such as "IPCUST"), use it as given.
**Done when:** Every open point has an answer.

### 4. Stage the text fixes as suggestion cards
Read the exact paragraph text with `read_doc_section`. Then call `propose_doc_edits` once per report section (front table, then each body section in order, then Reserve and Next Steps), with a short bold header in chat before each call.
- Keep each `old_text` to the words that change. For table cells, anchor on the label cell plus the value cell, joined with \n.
- Qualify with Nathan's words ("reportedly", "could", "appears", "unable to confirm"). Never invent a source document.
- For repetition, keep the fuller statement in the most logical section and cut the other back to a short reference ("the Section 7 exclusion set out above").
- Split long sentences and remove semi-colons without changing meaning.
- Keep the card reasoning to one short sentence.
**Rule:** Empty table cells can't be staged as cards. Leave them for step 5.
**Done when:** All cards are staged. The chat reply is one or two lines plus any points still for Nathan.

### 5. Formatting sweep (after Nathan has reviewed the cards, or when he asks)
Write directly with `execute_office_js`. Check the expected text of each target paragraph before writing, and stop if it doesn't match.
- Fill the empty reserve cells with the confirmed figures. Use "—" where no figure applies. Make the front reserve table and "Reserve for Insurer" match the body table.
- If the front table has no row for an item, say how you've handled it (for example a combined "Adjuster and Engineer Fees" row) and offer an alternative.
- Fonts that differ from neighbouring cells or paragraphs (applied suggestions often lose the font) should be set to match their neighbours.
- Remove trailing and double spaces.
- Make apostrophes match the majority style (straight or curly).
- Set currency to two decimal places.
- Format report tables per how-i-write: grey header row (#D9D9D9) and one point smaller than body text.
- Read back the figures and fonts.
**Rule:** Leave underlined or bold headings, bold front table labels, numbered lists, the signature block and pending tracked changes alone. Nathan decides those in final review.
**Done when:** The read-back confirms the figures, fonts and table style.

### 5b. Document Inspector clean-up (always, as the last change to the file)
Remove everything the Word Document Inspector flags, except headers and footers. This covers the following.
- Document properties and personal information, including author, last modified by, title, company and revision.
- Custom properties and document server properties, including ContentTypeId and MediaServiceImageTags.
- Content type information and customXml parts.
- Task pane add-ins (web extensions).
- Comments, revisions, versions and ink. If tracked changes or comments are still pending, stop and ask Nathan first.

How to run it:
- **Word add-in (Office.js):** clear `context.document.properties` (author, title, subject, keywords, comments, category, company, manager, lastAuthor) and delete every custom property. Then tell Nathan to run File > Info > Check for Issues > Inspect Document and Remove All for everything except Headers, Footers and Watermarks. Office.js can't remove customXml or add-ins.
- **Saved .docx on Nathan's PC:** close the file, then use Word COM in PowerShell. Open the file, call `RemoveDocumentInformation(99)` (wdRDIAll), set `RemovePersonalInformation = $true`, save and close. This leaves headers and footers alone.
- **No Word available:** unzip the .docx. Blank docProps/core.xml, delete docProps/custom.xml and the customXml folder, and delete word/webextensions. Remove their entries from [Content_Types].xml and the .rels files, then rezip.

**Rule:** Never remove headers, footers or watermarks.
**Done when:** You have read back docProps and the part list. Core properties must be blank, with no custom.xml, customXml or webextensions parts. The header and footer parts must be unchanged in size.

### 6. Report
Give short bullets covering what changed (tables, text, fonts) and a line saying the edits weren't tracked if Track Changes was off. Then list what was deliberately left for Nathan's final review, including any front table entries still vague and any pending tracked changes.
**Done when:** Nathan has a clear list of what's left.