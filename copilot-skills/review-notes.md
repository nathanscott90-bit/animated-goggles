---
name: "review-notes"
description: "Turn Nathan's shorthand review notes (Review Notation) into a styled claim file note with parent/child fields, key dates, an adjustment table with checked totals, exclusions and open queries."
---

## Global rules

- IF this skill runs, THEN apply the Global rules in construction-engineering-claims-mentor first (qualification, cover language, brevity, AI tells, language, questions). The rules below add to them.
- Exception: this skill sets the file note format (styled headings, bold, tables).

## When to use
Nathan has typed working notes in Review Notation (below), or his older `<... />` style notes, and wants them turned into a file note. Also use it when he says "write up my notes", "build the file note", "total my adjustment" or "/review-notes".

## Review Notation (what Nathan types)
One line = one item. The prefix sets the type. Indent with `-` to make a child of the line above.

| Prefix | Meaning | Becomes |
|---|---|---|
| `## Name – date` | Document being reviewed (parent) | Heading 2 under Document Review |
| `F:` | Finding (what the document says) | Review Field "Finding:" |
| `L:` | Logic (my reasoning) | Review Field "Logic:" |
| `O:` | Outcome (decision) | Review Field "Outcome:" |
| `N:` | Note / aside | Review Field "Note:" |
| `P:` | Policy or document wording, verbatim | Review Quote |
| `Label:` (any other short label) | Custom field, e.g. `Timeline concern:` | Review Field with that label |
| `- text` / `-- text` | Child / grandchild of the line above | List Bullet 2 / List Bullet 3 |
| `@ dd/mm/yyyy Event` | Key date | Key Dates field, sorted by date |
| `= Insurer: £30,000` | Position | Position Summary field |
| `+ Item \| basis \| 1,000.00` | Adjustment line | Adjustment table row |
| `+ Item \| basis \| TBC` | Adjustment line not yet valued | Table row showing TBC |
| `x Item \| amount \| reason` | Excluded from adjustment | Excluded from Adjustment list |
| `? text` | Query or action | Stays in place as a child AND is copied to Open Queries |
| `{120,343.44 / 1.15 / 18}` | Calculation | Work it out; show the sum and the result |
| `<text/>` | Legacy note | Read as F:, L:, N: or P: from the content |

## Output structure (always this order)
1. Title "Claim Review: Document Review File Note" and a meta line: Date | Prepared by | Information received.
2. Heading 1 **Position Summary**: positions (`=`), claim presented, provisional adjustment, one-line indication against the offers.
3. Heading 1 **Key Dates**: every `@` line and any date found in the notes, oldest first. Flag dates that conflict between documents.
4. Heading 1 **Document Review**: one Heading 2 per document (parent). Under it, fields in the order Finding, Policy basis, Logic, Detail, Outcome, Note. Children sit under their parent field as List Bullet 2.
5. Heading 1 **Adjustment Calculation**: Method and Benchmark fields, then a 3-column table (Item | Basis | Amount (£)), header row bold, last row "Provisional total" bold. Then Heading 2 **Excluded from Adjustment** as a List Bullet list.
6. Heading 1 **Open Queries and Further Actions**: every `?` line plus any outstanding item, as List Bullet.
7. Heading 1 **Appendix: Original Working Notes**: Nathan's raw notes, kept word for word.

## Styles (create if missing, via execute_office_js + addStyle)
- **Review Field** (paragraph, based on Normal): Aptos 12pt, black, no indent, 6pt after.
- **Review Label** (character): bold, #0F4761. Applied to the label and colon only ("Finding:").
- **Review Quote** (paragraph): Aptos 11pt italic, #404040, indented 36pt left and right.
- Children use the document's List Bullet 2 (List Bullet 3 for grandchildren). Lists use List Bullet.
- Headings use built-in Heading 1 and Heading 2. Never fake headings with bold text.

## Calculations and totals (check every one)
1. Recompute every `{ }` sum and every figure in the adjustment rows with code_execution or by hand. Round to 2 decimal places.
2. Total = sum of numeric rows only. List TBC rows by name next to the total so it reads as a provisional figure.
3. If Nathan's figure differs from the recomputed one, keep his figure and add "(note recorded £X)" or flag it. Never change it silently.
4. Check component totals (e.g. estimated + final against the claim figure) and add any gap to Open Queries.
5. In Position Summary, compare the provisional total with each party's position.

## Rules
- Keep the substance of the notes. Tidy the wording; do not add findings, conclusions or figures Nathan did not make.
- UK English, dd/mm/yyyy dates, £ with commas. Short, direct, professional. No em or en dashes.
- Build the note section by section (one execute_office_js call per Heading 1) and read back styles after each.
- Never put headings or body text inside a table cell. After inserting the table, check that cell (0,0) holds only "Item".
- Finish with verify_doc. Report the total, any TBC items and any figure discrepancies in 2 to 3 lines.

## Example
Input:
```
## Musgrave Transport – original module transport
F: {32,610 / 28} per module, required by 29/09/2025
L: couldn't deliver module 2 – non-fulfilment (Thurston T&Cs)
- transport only paid once in any event
O: excluded
x Original transport | £32,610 | paid once; non-fulfilment
? Musgrave insurance – potential recovery, parked
+ Partitions | {75,000 / 1.15 / 18} less 500 defects | 3,123.19
```
Output: Heading 2 "Musgrave Transport – Original Module Transport"; Finding "£32,610 for 28 modules (£1,164.65 per module), required by 29/09/2025"; Logic with one child bullet; Outcome "Excluded from adjustment"; one exclusion line; one Open Query; one table row of £3,123.19 (£75,000 ÷ 1.15 ÷ 18 = £3,623.19, less £500).