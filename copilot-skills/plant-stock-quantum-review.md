---
name: "plant-stock-quantum-review"
description: "Review an Insured's plant, cable or stock claim schedule against their invoices, apply the policy basis (reinstatement or market value), set a defensible market value % and build a fully referenced adjustment workbook."
---

# Plant and stock quantum review

Use this when Nathan asks for a quantum review, an adjustment or a traceability check of a claim for lost or stolen plant, cable, tools or stock.

## 1. Gather and confirm sources
- Read PROJECT-INSTRUCTIONS.md in ClaimCache first.
- Find the Insured's claim schedule or claim book and the supporting invoices or POs. Note who sent each one and when (for example, "Vicky's email of 8 Dec").
- Check that the files on disk match the email attachments. Count the attachments and confirm that every one was used.
- List any secondary sources (purchase extracts, replacement pro-formas, delivery notes, the Prelim report, emails to Insurers) and say what each was used for. Flag any source whose origin is unclear and use it only for cross-checking.

## 2. Trace every claimed line
- Match each line to an invoice by item, size and length, and record the quantity, the rate, the invoice number and the tax point date.
- Flag the following:
  - invoices dated after the date of loss, which are likely replacement stock and cannot be the stolen items
  - invoices delivered to another site or customer
  - invoices for the wrong item (for example, terminals rather than cable)
  - invoices whose number differs from the PO cited, or that carry handwritten references
  - extra invoices on the same PO that the Insured did not cite
  - quantities claimed beyond those evidenced
  - lengths or specifications that differ between the claim and the replacement quote
  - errors in the claim book, such as duplicate citations, wrong prices or formulas that point at empty rows
- Note whether the invoices cover raw material only (for example, cable without plugs), which would understate the cost of a finished item.
- State the stock-rotation assumption: is the newest or the oldest stock treated as the stolen stock? Ask Nathan to check it.

## 3. Apply the policy basis
- Read the policy wording on file (for example, Contractors Plant Section, Cover A limit of liability). Quote the basis of settlement, such as reinstatement if bought new within 24 months of the loss and market value otherwise.
- Check for these:
  - whether "market value" is defined
  - provisos that limit payment to market value unless reinstatement goes ahead without unnecessary delay, and whether proof of replacement or payment is held
  - average or underinsurance clauses
  - whether a wear and tear exclusion applies to the peril
  - the excess
- Split the evidenced lines into reinstatement and market value according to the purchase date.

## 4. Set the market value %
- Never treat a placeholder as settled. Leave the % in one input cell that every figure flows from, and let Nathan set it.
- Support a suggested % with:
  - the age at the date of loss (how far past the threshold)
  - a reasoned service life, straight-line, giving a range. Mark this as an assumption unless a published source supports it.
  - current used prices compared with the new replacement rates. Give the full link, the date listed and the date viewed for each, and treat thin evidence as indicative only.
- Give a suggested figure, a defensible range and how far each 5% step moves the offer.

## 5. Build the workbook
Save it to Desktop\claude outputs as "#[ref] Draft - [Item] Adjustment - [Insured] [dd.mm.yy].xlsx". Never overwrite claim files. Include these tabs:
- **Adjustment:** a summary with the claimed total, the evidenced reinstatement total, the evidenced market value total (driven by the input %), the adjusted loss, the excess, the net figure and the unevidenced balance
- **Invoice trace:** every line with its supplier invoice number and tax point date
- **Mismatches:** errors in the claim book
- **Market value basis:** the policy wording, the market evidence with links and dates, and the figures at the range of %
- **Queries:** draft queries for the Insured

Every rate must cite its source (invoice number, pro-forma number and revision with date, or listing link and dates). Mark assumptions and unconfirmed figures as such.

## 6. Report back
- Lead with the net offer on the evidence held, against the amount claimed, and the balance still needing evidence.
- List the main traceability problems in a numbered list.
- End with what Nathan needs to decide (the market value %, the stock-rotation assumption).
- If asked for an email to Insurers, use adjuster-correspondence and how-i-write. Show any figure that depends on an unset % in brackets. Give the email as plain text to copy into Outlook. Never send it from Gmail.