# CareBot Healthcare AI — Clinical note architecture

**Week 1 · Proposed design · Synthetic data only**

CareBot will take a synthetic clinical transcript as text. Named entity recognition (NER) will find mentions of diagnoses, medication and follow-up. The application will link each fact to its source and return structured JSON alongside a one-paragraph draft from a large language model (LLM).

| Status | Evidence and scope |
|---|---|
| Completed setup | The supplied project snapshot shows a Python 3.11 environment, repository folders, three planning documents and a data inspection notebook. The inspection covers 30 synthetic notes. |
| Proposed | Model training, the FastAPI endpoint, clinical extraction, summarization, validation, failure handling and load tests are design work. The snapshot shows empty pipeline modules. |
| Still to measure | Model accuracy, summary quality, memory use and response time. The exact biomedical model and local LLM remain open choices. |

![CareBot system diagram. Offline training supplies a versioned model. The transcript pipeline extracts and checks facts before generating a draft. Failure paths return a reason or withhold the summary.](diagrams/system_architecture.png)

Read the center column from top to bottom. The left side shows how to build and evaluate a model offline. The right side shows where processing can stop. The dashed arrow carries test results only.

## 1. Data boundaries and training

**No real patient data.** Generate fictional cases from scratch. Accept only approved synthetic fixtures listed in a local manifest with their source, content hash and generator version when available. Check membership before inference. A caller-provided flag alone cannot establish provenance. Exclude unverified supplementary files. Keep transcripts, prompts and predictions out of logs and Git.

| Dataset | Use | Separation rule |
|---|---|---|
| New synthetic cases | Start with 500 training, 100 validation and 100 independent robustness examples. These counts are estimates. | Assign whole scenario families to one split before paraphrasing. Remove near-duplicates across splits. |
| `data/raw/p109_clinical_notes.csv` | Reserve all 30 supplied notes for acceptance testing. The accompanying dictionary declares them synthetic. | Pass only `transcript` to the models. Keep `note_id` in the test harness and join the three `expected_*` fields after inference. |

1. **Annotate the source.** Mark non-overlapping character spans for condition, medication, dose, frequency, duration and follow-up time. Separately label whether each condition is affirmed, negated or uncertain, the medication action and links between spans. Include absent fields, multiple drugs, uncertainty, historical mentions and conditional visits.
2. **Train and compare.** Compare a rules-only baseline with a custom [spaCy NER model](https://spacy.io/api/entityrecognizer) trained on the synthetic spans. Benchmark a compatible [scispaCy biomedical model](https://allenai.github.io/scispacy/) after checking its provenance and license. A disease or chemical mention alone cannot establish a diagnosis or prescription.
3. **Select and freeze.** Use validation results to select one NER pipeline with acceptable recall and latency. Save model weights, tokenizer, rules, schema, prompt, LLM version and split manifest together. Lock these before robustness and acceptance tests. Keep the previous working version for rollback.

## 2. Processing one transcript

Use a single Python application with one internal orchestration function in `src/services/pipeline.py`. The proposed `POST /v1/notes/summarize` endpoint accepts a JSON object with one `transcript` string. Call the same function from `training/evaluate.py` during offline checks.

| Stage and repository location | Processing contract |
|---|---|
| Intake · `api/routes/clinical.py`, `src/data/` | Check source, type, nonblank text and a configurable byte limit. Keep the original string in memory. Normalize whitespace on a working copy and retain an index back to the original. |
| Segmentation · `src/data/preprocessing.py` | Preserve sections, speaker turns and negation cues. Split long notes at sentence boundaries. Merge overlapping predictions by original offsets. Reject inputs that cannot fit safely without truncation. |
| Biomedical NER · `src/nlp/ner.py`, `rules.py` | Detect candidate entities once. Add rules for units, timing and headings such as Dx, Rx and F/U. Keep each candidate's label, start and end. |
| Clinical context · `src/nlp/context.py` | Use [medspaCy ConText](https://github.com/medspacy/medspacy) and scoped rules to distinguish negated, possible, historical and family mentions. Capture start, continue and stop actions. Keep stopped drugs out of the active list. |
| Entity linking · `src/nlp/entity_linker.py` | Resolve names against a small approved vocabulary when unambiguous. Preserve original wording. Use clause boundaries and action cues to attach dose, frequency and duration to the right drug. Link follow-up time and conditions to the visit. Flag competing links. |
| JSON and evidence · `src/schemas/`, `src/validation/` | Apply [strict Pydantic validation](https://docs.pydantic.dev/latest/concepts/strict_mode/). Check ranges, text slices, allowed statuses and relationships. Store missing attributes as `null` and missing lists as `[]`. Never infer a missing diagnosis from symptoms. |
| Summary · `src/summarization/` | Give a local instruction model the delimited source and checked JSON. Treat transcript text as data. Request one short paragraph that preserves uncertainty, actions, doses and conditions. The LLM cannot rewrite the JSON or call tools. |
| Final checks · `src/services/pipeline.py` | Compare claims, numbers, units, drug actions, negation and required facts with the evidence. Withhold an unsupported paragraph. Return each draft without waiting for approval. Any future clinician sign-off sits outside the request path. |

## 3. Worked example

Five supplied notes (N01, N07, N13, N19 and N25) repeat the same time interval in a prescription and a follow-up. A keyword match alone can select the wrong occurrence. This new fictional example shows how separate offsets preserve the meaning.

```json
{"transcript":"Dx: Condition A. Start Drug B 5 mg daily for 4 days. Review in 4 days."}
```

The proposed response uses zero-based character ranges with an exclusive end. The two appearances of “4 days” start at positions 45 and 63.

```json
{
  "status": "draft",
  "diagnoses": [{"name": "Condition A", "assertion": "affirmed", "span": [4, 15]}],
  "medications": [
    {
      "name": "Drug B", "action": "start", "dose": "5 mg", "frequency": "daily",
      "duration": "4 days", "instruction_span": [17, 51], "duration_span": [45, 51]
    }
  ],
  "follow_up": [{"time": "4 days", "condition": null, "span": [63, 69]}],
  "summary": "The note records Condition A and instructions to start Drug B at 5 mg daily for 4 days. Review is planned in 4 days.",
  "warnings": []
}
```

## 4. Failure handling

Every error carries a request ID and a short reason code. Suppress raw validation payloads and stack traces in responses. Preserve valid fields only when their evidence is intact.

| Trigger | Proposed response and recovery |
|---|---|
| Unknown source, empty or oversized text | Reject before inference. Use HTTP 403 for unapproved input, 422 for invalid text and 413 for size limits. |
| Capacity exhausted or model unavailable | Return 429 with a retry delay when busy. Return 503 if the NER worker is unhealthy. Never manufacture a clinical record. |
| Conflicting dose, uncertain relationship or failed evidence check | Omit the disputed value, set `status=needs_review` and `summary=null`, provide the reason and skip the LLM. If the JSON itself fails schema checks, return a controlled 500 without a draft. |
| LLM timeout or transient failure | Allow one retry only for a transient failure with time left. Cancel generation at the deadline and return checked JSON with `status=partial`, `summary=null` and a warning. |
| Unsupported or incomplete summary | Discard the paragraph. Return checked JSON with `status=needs_review`, `summary=null` and a warning. Count the failed summary in evaluation. |

## 5. Performance and scaling

- **Start with one worker.** Load and warm the selected NER model, compiled rules and local LLM once at startup. Limit concurrent generation with a semaphore and keep model calls off the API event loop. Process each request in memory.
- **Bound the work.** Start with a 10-second request budget including queue time, reserving time to return a partial response. Cap input and generation tokens. Batch offline NER evaluation separately from interactive requests.
- **Measure before scaling.** Test 1, 5, 10 and 20 concurrent requests with short and long synthetic notes. Measure cold start, queue wait, per-stage time, p50/p95 latency, drafts per minute, peak memory and partial/error rates. Record hardware and model versions.
- **Scale the measured bottleneck.** Add workers only with sufficient memory for model copies. If generation dominates, test a smaller local model or bounded batching and repeat factuality checks. Keep the application stateless. The proposed prototype needs no database, broker or vector index.

## 6. Evaluation and release evidence

| Check | Evidence to collect | Proposed target |
|---|---|---|
| Entity recognition | Exact span and label precision, recall and F1 on independently annotated synthetic cases | Micro-F1 ≥ 0.85, plus per-label scores |
| Client extraction | Compare all 30 notes by ID. Normalize only case and whitespace. Compare the drug name plus its complete regimen, preserving doses and units. Exclude action verbs from this string and check actions separately. Count missing predictions as misses. | ≥ 27/30 matches per field. Also report all-three-correct notes. |
| Output contract | Validate every returned draft and test invalid, missing, overloaded and timeout cases | 100% schema-valid responses for their status |
| Summary quality | Audit each paragraph against its source. Divide the number of supported required facts included by the number expected across all 30 notes. A missing paragraph scores zero for that note. Track unsupported claims and returned paragraphs separately. | ≥ 95% required facts covered, zero observed unsupported claims |
| Service | Report 95th-percentile (p95) latency for complete drafts at each load. Report rejection, partial and error rates separately. | Initial goal of p95 ≤ 2 s for extraction and ≤ 10 s end-to-end at one concurrent request |

The 30 notes have six recurring diagnosis–medication combinations and no reference summaries or entity offsets. Report acceptance results separately from robustness tests. Automated checks can miss errors, so review every acceptance draft against its source. These targets are proposed engineering goals, separate from the five client acceptance criteria. Clinical use would require separate validation.
