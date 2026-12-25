# Acceptance Criteria Mapping — CareBot Healthcare AI

## 1. Objective

Map each client acceptance criterion to a proposed
development timeline, implementation approach and
measurable evidence of completion.

## 2. Acceptance Criteria Mapping

| ID | Acceptance Criterion | Planned Week | Evidence |
|---|---|---|---|
| AC-01 | Extracts diagnosis/meds/follow-up from 30 test notes | Weeks 4-6, 9 | Predictions for all 30 notes, comparison with expected values and evaluation report |
| AC-02 | Structured JSON output | Weeks 6-7 | Generated JSON files and schema validation results |
| AC-03 | Summary paragraph generated | Weeks 7-8 | Generated clinical summaries and factual consistency evaluation |
| AC-04 | No real patient data used | Throughout project | Synthetic data declaration, provenance records and privacy checks |
| AC-05 | GitHub submitted | Week 11 | Repository URL, README, source code and commit history |

## 3. Implementation Approach

### AC-01: Clinical Entity Extraction

Use pretrained biomedical NER, custom entity annotations,
clinical context detection and rule-based extraction.

Evaluate predictions against the expected diagnosis,
medication and follow-up fields in the 30 test notes.

### AC-02: Structured JSON Output

Define a clinical JSON schema using Pydantic and validate
all extracted fields before returning the output.

### AC-03: Clinical Summary Generation

Use an LLM with the original transcript and extracted
clinical information to generate a factual summary.

### AC-04: Data Privacy

Use only verified synthetic datasets and maintain
separate training, validation and acceptance datasets.

### AC-05: GitHub Submission

Maintain version-controlled source code, documentation,
configuration files and evaluation reports.

## 4. Proposed Evaluation Metrics

| Metric | Proposed Target |
|---|---|
| Acceptance notes evaluated | 30/30 |
| Entity extraction F1-score | >= 85% |
| Field-level exact match accuracy | >= 90% |
| JSON schema validity | 100% |
| Summary completeness | >= 95% |
| Unsupported clinical claims | 0 |
| Real patient records used | 0 |
| GitHub repository submission | Completed |

These are proposed targets, not achieved results or
official client-defined performance thresholds.

## 5. Risks and Unresolved Criteria

| Criterion | Risk or Uncertainty | Planned Resolution |
|---|---|---|
| AC-01 | Limited training data and final NER model not selected | Generate synthetic data and benchmark biomedical models |
| AC-02 | Final JSON schema not defined | Implement Pydantic schema validation |
| AC-03 | LLM not selected and reference summaries unavailable | Compare LLMs and prepare reference summaries |
| AC-04 | Supplementary data provenance requires verification | Verify all datasets before use |
| AC-05 | Final repository submission pending | Maintain Git commits and submit completed repository |

## 6. Conclusion

An implementation approach has been identified for all
five acceptance criteria. However, model selection,
additional training data, summary evaluation and final
testing remain unresolved.

The proposed timeline may be adjusted according to
development progress and client requirements.

**Status:** Acceptance criteria mapping completed.