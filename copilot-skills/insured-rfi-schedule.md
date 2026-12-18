---
name: "insured-rfi-schedule"
description: "Tidy, simplify and reword a claim RFI spreadsheet into a plain, helpful schedule for the Insured to work through, without prejudicing Insurers' position."
---

## When to use
When Nathan asks to tidy, simplify or reword an RFI / request for information spreadsheet for the Insured (e.g. "tidy this RFI for the Insured", "make this RFI plain English", "word this for the Insured without prejudicing Insurers").

## Inputs
- `target` — the RFI sheet (default: the active sheet). Expect a list of information items, often with date requested, date provided, comments and a "why we need this" column.

## Goal
The RFI sheet has plain one-line items grouped under headings, "Where you might find it" and "Why we need this" columns, a short non-prejudice note, shaded Insured input columns with a Status dropdown and a live status summary, and it has been re-read with no errors.

## Rules (apply throughout)
- Apply the Global rules in construction-engineering-claims-mentor and the style in how-i-write first. No em or en dashes, no stock phrases, no bold except the header and group rows, no item tags (R1, P1).
- Never prejudice Insurers. No wording that states or implies cover, exclusion, breach or liability ("confirm your policy covers this loss", "so the claim can go ahead", "the third party responsible", "conditions that need to be met"). Use neutral reasons ("relevant to how the policy applies", "anyone you think may be responsible").
- Each "Why we need this" must be specific to its own item. Never repeat a generic reason across rows.
- Items one plain line each, framed as a request for the Insured's information or view, not a presumption ("Which damage you believe the incident caused").
- No send-by deadline or overdue tracking. The Insured sends records when they can. Remove any existing "Please send by" field and overdue logic.
- Never imply later records will be ignored.

## Steps

### 1. Read the sheet
Use get_cell_ranges on the used range. Note the claim reference, date requested values, existing items, any status formula and freeze panes.
**Done when:** every existing item and its date requested are captured.

### 2. Rewrite and merge items
Merge overlapping items without asking (e.g. repair vs replacement, programme vs stage of works, contractors vs suppliers, experts vs solicitors, third parties vs their insurers if duplicative). Reword each into one plain line. Group under plain headings such as The incident, The damage and repairs, The amount claimed, The contract and works, Other parties. For each item write "Where you might find it" (likely record holder or document) and a specific neutral "Why we need this". Add helpful asks where relevant: keep failed parts and records and do not dispose of them without speaking to us first; do not agree anything or accept responsibility with others without speaking to us first. For liquidated damages or similar, add "Asking does not mean these form part of the claim."
**Done when:** every original item is either kept or merged into a named item.
**Produces:** a list of merges to report to Nathan.

### 3. Rebuild the sheet
With execute_office_js, unmerge and clear the sheet (contents, formats, validation, conditional formats), then write:
- A1 title "Information we need for claim [ref]", A2 "Updated [date]" as typed text, A3 the status summary formula.
- A4:H4 merged, wrapped intro: work through the list and fill in the shaded columns; send what you can as it becomes available; if you do not hold an item or someone else holds it, say so in the comments; then "We are asking for this information to help us assess your claim. Asking for it does not mean that Insurers have accepted or declined the claim, and all their rights under the policy remain reserved. If anything is unclear, please call us."
- Header row: No | Information needed | Where you might find it | Why we need this | Date requested | Date provided | Status | Your comments.
- Group heading rows merged across A:H, text in A only, B left empty.
- Item rows: A `=IF(Bn="","",COUNTA(B$first:Bn))`, original date requested in E, "Outstanding" in G.
- Status summary: `="Status: "&COUNTIF(G,"Provided")&" provided, "&COUNTIF(G,"Part provided")&" part provided, "&COUNTIF(G,"Not available")&" not available, "&COUNTIF(G,"Outstanding")&" outstanding, of "&COUNTA(B)`.
**Done when:** the status formula returns a sensible count matching the number of items.

### 4. Format
Calibri 11 body, Calibri 10 table, title 14 bold. Grey #D9D9D9 bold header row; group rows #F2F2F2 bold, left aligned. Thin #BFBFBF borders, wrap text, top alignment. Dates dd/mm/yyyy. Shade F:H on item rows #EAF1FB. Status dropdown list: Outstanding, Part provided, Provided, Not available; green font when Provided. Column widths approx A 28, B 260, C 170, D 250, E 68, F 68, G 80, H 200 points; autofit rows. Freeze to the header row, hide gridlines, landscape, fit to one page wide, header row as print title.
**Done when:** a getImage() of the top and bottom of the table looks clean.

### 5. Verify
Re-read A1:H[last] as text: no # errors, numbering runs 1 to N, dates display dd/mm/yyyy, status summary correct, dropdown rule present, freeze location correct.
**Done when:** all checks pass; state anything not checked (e.g. print preview).

### 6. Report
Short reply: what changed, the merges made (original items combined), wording removed for prejudice, and anything for Nathan to check.
