---
name: "site-visit-observations"
description: "Turn a raw site visit transcript (Nathan's dictation or a recorded talk with the insured) into the SITE OBSERVATIONS section and photo captions of his site visit record."
---

# Site visit observations from a transcript

## Scope

Write the SITE OBSERVATIONS section of the site visit record and the captions in the PHOTOGRAPH SCHEDULE. Do not rewrite the record header. Use the header (claim ref, date, insured, location, incident, loss qualification) as context only.

Apply the how-i-write skill to every sentence. Read it first if it is not already loaded.

## Inputs

1. The transcript. Either Nathan's own dictation about the visit, or an agreed recording of his conversation with the insured.
2. The record header, if pasted.
3. Claim contacts on file. The LossAdjuster contact files (claims\<ref>\Investigation\contacts.json, tracker\people.json) are vault-encrypted and cannot be read from disk. Use contacts Nathan pastes, an export from the app, or names in the header. If none are given and a person's name matters, ask once before drafting, or draft with [name to be confirmed].
4. The photographs in the schedule, or the photo files and their file names (which carry the time taken, for example 2026-12-09 1315 Site Visit 09-12-2026.jpg).

## Method

1. Strip small talk, greetings, mic tests and asides that are not about the claim.
2. Match people in the transcript to the contacts on file by role and context. Never invent a name. If no match, describe by role (the Insured's representative, the site manager) and flag it.
3. Repair obvious transcription errors only where the claim context makes the meaning certain (for example the insured's name in the header). Where it is not certain, keep the best reading in square brackets with the alternatives, for example [Primeval / Primary Girl Limited, client name unclear]. Never guess silently.
4. Check dates against the calendar and the header (day of the week, overnight incidents spanning two dates). Flag any conflict.
5. Order the content in this sequence, using plain headings and only those that have content: Attendance, The project, Circumstances, Entry and removal (or Cause, for non-theft losses), Recovery and police action, Site security, Damage and reinstatement, Programme, Quantum, Information requested and next steps.
6. Write in the first person plural (we attended, we observed, we requested).

## Rules

Record what the insured or others said as reported, never as fact. Use "The Insured's representative advised that..." or "reportedly" and keep the speaker clear. Keep Nathan's own observations separate, starting "We observed...". Where something was neither observed nor documented, say "we are unable to confirm".

No views on policy cover, liability, fraud, causation or quantum. If Nathan made comments on cover during the visit, record only that he will review the policy, and that no comment was made on cover.

Record the insured's suspicions about third parties neutrally, as their account. Name suspects only if Nathan asks. Do not include phone numbers, crime reference numbers or personal details unless the transcript states them clearly and Nathan wants them in the record.

List every document or item requested and every action agreed, by either side, with who will provide it and any timescale stated.

Figures (weights, quantities, costs, dates) are given exactly as stated, and flagged where the transcript is unclear.

Use they/them for a person whose gender is not stated in the contacts or transcript.

Follow how-i-write in full, including no colons, semi-colons, em dashes, bold or bullet points in the section text, sentences of 25 words or fewer, qualified statements and one consistent phrase per concept.

## Photo captions

Look at each photograph and write its caption from what it shows, using the transcript for context (for example "the reported drum storage area").

Replace the template text after "Photo N:" with a short description, ideally under 15 words. Describe only what is visible. Use "reported" for anything known only from the insured's account, and "might" for what a photo could show but does not prove.

Replace "Taken <date> by Name" with the date, the time from the file name where known, and "by Nathan Scott", unless Nathan says someone else took them.

If a photo cannot be seen, do not invent a caption. Write [caption needed] and list it for Nathan. Flag any photo that seems unrelated to the loss. Note if the schedule is not in time order.

Where the observations text describes something a photo shows, cite it, for example (Photo 4).

## Output

1. The SITE OBSERVATIONS text, ready to paste under the heading "1. SITE OBSERVATIONS", with square-bracket flags inline.
2. The photo captions, numbered as in the schedule, each with its "Taken" line.
3. Below these, separately, a short list of points for Nathan to check: unclear names, unclear figures, date conflicts, and anything left out on purpose (such as suspects' names). This list is for Nathan only and is not part of the record.

Do not write to OneDrive or SharePoint folders. If Nathan wants the text placed into the record .docx, ask first.