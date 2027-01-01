# CareBot Healthcare AI | Week 2 approach note

CareBot will help clinic staff prepare records from synthetic transcripts of doctors’ notes. This plan explains how to build and verify each of the five deliverables.

## 1. Extract diagnosis, medication and follow-up from 30 test notes

- **Method** - Pass only the transcript to the extractor. Use custom named entity recognition (NER) to locate phrases and context rules to connect each drug to its instructions and each review to its timing.
- **Tools** - Python, pandas, spaCy and medspaCy.
- **Expected output** - One result per note ID with diagnosis, medication instructions and follow-up.
- **Check** - After prediction, join results to the expected fields by ID. Report exact matches out of 30 for each field and for all three together. Ignore case and extra spaces only. Count missing predictions as errors.

## 2. Return structured JSON

- **Method** - Use a schema that allows multiple diagnoses, medications and follow-ups. Keep the original source positions. Use empty lists for absent groups and null for missing attributes.
- **Tools** - Pydantic, Python’s json module and pytest.
- **Expected output** - One JSON object per note with typed fields and a processing status.
- **Check** - Parse all 30 outputs and validate the schema. Test missing fields, multiple drugs and wrong types separately. Verify each extracted phrase against its source.

## 3. Generate a summary paragraph

- **Method** - Give the original transcript and checked fields to a language model. Ask for one paragraph that preserves uncertainty, medication changes and follow-up conditions.
- **Tools** - A local large language model (LLM), a versioned prompt and a review checklist.
- **Expected output** - One draft paragraph per successful note. Flag failures and withhold unsupported text.
- **Check** - Compare every draft with its transcript. Count missing facts, unsupported claims, changed doses and failed summaries. Report paragraph coverage out of 30.

## 4. Use only synthetic data

- **Method** - Use the 30 synthetic notes for evaluation and new fictional cases for development. Record each source and keep unverified material outside training, testing and prompts.
- **Tools** - Client data dictionary, source register, Python checks and .gitignore.
- **Expected output** - A record of approved synthetic sources and separate development and acceptance sets.
- **Check** - Check every source before use. Check for overlap across splits and inspect staged files, notebook outputs and logs before publishing.

## 5. Submit the GitHub repository

- **Method** - Organise the source code, dependencies, documentation and tests. Include setup instructions and a reproducible example using fictional input.
- **Tools** - Git, GitHub, VS Code and pytest.
- **Expected output** - A repository URL and commit ID with a README and evaluation evidence.
- **Check** - Test the documented setup from a fresh clone. Confirm reviewer access, rerun checks, and verify that secrets and raw notes are excluded.

## Data understanding and model choice

**Task type.** Choose classification for extraction. NER assigns labels to words or spans. The transcript is the only model feature. Summary writing is text generation, while JSON formatting is a software step.

**Inspection.** The client dictionary identifies `p109_clinical_notes.csv` as synthetic. Its 30 unique notes have five text columns, no blanks and no duplicate rows. Note lengths range from 12 to 30 words.

| Column | Role | Observed distribution |
|---|---|---|
| `note_id` | Identifier for matching results | 30 unique IDs |
| `transcript` | Free-text input | 30 unique strings, 21.1 words on average |
| `expected_diagnosis` | Reference condition phrase | Six values, five notes each (16.7%) |
| `expected_medication` | Reference regimen text | Six values, five notes each (16.7%) |
| `expected_follow_up` | Reference time phrase | One month in 10 notes (33.3%). Three days, one week, ten days and two weeks in five notes each (16.7%). |

These are reference-value frequencies. The file lacks token annotations, so token class balance is unknown. All three references are for scoring only.

### Three approaches to compare

1. **Rules baseline.** Match clinical headings and time expressions. Fast to inspect, but unfamiliar phrasing can break a rule.
2. **Custom NER.** Train spaCy on new synthetic notes with labelled spans. It can learn varied phrasing but needs consistent annotations.
3. **Hybrid pipeline.** Combine custom NER with context and linking rules. Validate the JSON before asking an LLM to write a paragraph. This adds checks and computation.

Start with the rules baseline. Compare all three on separate synthetic development cases using field accuracy, summary errors, latency and cost. Prefer the hybrid design if it reduces errors within the agreed budget. Freeze the chosen pipeline before acceptance testing. The supplied templates have already been inspected, so assess generalisation on fresh synthetic scenarios.

**Reproduce the analysis** with [the Week 2 notebook](../../notebooks/week_02_data_understanding.ipynb). See also [risks and open questions](risks_and_open_questions.md).

**Method references** — Hugging Face documentation on [token classification](https://huggingface.co/docs/transformers/tasks/token_classification) and [summarisation](https://huggingface.co/docs/transformers/tasks/summarization).
