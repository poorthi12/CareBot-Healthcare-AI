# CareBot Healthcare AI | Week 2 risks and open questions

The proposed contacts are roles for the client to confirm. A small clinic administration team may assign several decisions to one person.

## 1. A model could memorise six combinations

Each diagnosis appears with one medication regimen. Create separate fictional cases with varied pairings and wording. Keep related templates in the same data split.

**Question for the data lead.** Can we approve a separate synthetic challenge set?

## 2. Treatment duration can look like follow-up

In five notes, the same time phrase describes both a prescription and a return visit. Link each phrase to its clause and flag unclear cases.

**Question for the clinical lead.** Should a conditional follow-up include the trigger as well as the time?

## 3. A status error could change the meaning

Test suspected and negated diagnoses, family history and stopped drugs. Preserve the status for every mention and flag conflicts for review.

**Question for the clinical lead.** Which statuses should appear in the active record?

## 4. The summary could invent or omit a fact

The CSV has no reference paragraphs. Check every draft against the transcript and withhold any paragraph containing an unsupported statement.

**Question for the clinical reviewer.** Who will review drafts and define an acceptable omission rate?

## 5. Patient information could enter a demo

Restrict input to approved fictional examples. Keep raw notes and prompts out of logs, screenshots and Git. Clear notebook previews before sharing.

**Question for the privacy lead.** Who approves new synthetic sources and repository access?

## 6. Generation could be too slow or expensive

Measure time and cost per note on the intended device. Reuse the loaded model and limit concurrent requests. Return checked JSON with a warning on timeout.

**Question for the product owner.** What response time and cost per note can the clinic support?

## 7. The clinic may expect a different JSON format

Agree on sample records for missing fields and multiple medicines. Version the schema and test the examples before connecting the clinic interface.

**Question for the integration lead.** Does the clinic require a particular schema or naming convention?

## Decisions to get first

Confirm permitted data sources and the expected JSON format before preparing examples. Agree on how to represent uncertainty and conditional visits before annotating synthetic notes. Set the review and cost targets before model selection.
