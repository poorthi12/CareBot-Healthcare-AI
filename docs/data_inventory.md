# Data Inventory — CareBot Healthcare AI

## 1. Objective

Inspect the provided data pack, identify data quality issues,
and map the available datasets to the project acceptance criteria.

## 2. Dataset Inventory

| Dataset | Contents | Purpose |
|---|---|---|
| p109_clinical_notes.csv | 30 records, 5 columns | Primary acceptance testing |
| aiml_healthcare_symptoms.csv | 800 records, 17 columns | Healthcare reference |
| aiml_healthcare_test_cases.txt | 13 lines | Supplementary testing |
| aiml_labelled_samples.json | 42 labelled entries | NLP reference |
| p109_data_dictionary.md | 11 lines | Dataset documentation |

## 3. Primary Dataset

**File:** `p109_clinical_notes.csv`

- Total records: 30
- Total columns: 5
- Missing values: 0
- Duplicate rows: 0
- Data source: Synthetic
- Purpose: Clinical entity extraction and acceptance testing

### Column Description

| Column | Description |
|---|---|
| note_id | Clinical note identifier |
| transcript | Doctor's clinical transcript |
| expected_diagnosis | Expected diagnosis |
| expected_medication | Expected medication details |
| expected_follow_up | Expected follow-up instructions |

### Expected JSON Output Example

```json
{
    "note_id": "N01",
    "diagnosis": "viral fever",
    "medication": "paracetamol 650 mg twice daily for 3 days",
    "follow_up": "3 days"
}
```

## 4. Supplementary Datasets

- **Healthcare Symptoms:** Contains symptoms, demographics, vital
  signs and diagnoses. No duplicate rows detected. Complete
  missing-value verification is pending.
- **Healthcare Test Cases:** Contains general healthcare
  classification and evaluation scenarios.
- **Labelled Samples:** Contains text, intent and confidence
  fields in the inspected samples, rather than NER annotations.
- **Data Dictionary:** Confirms the primary dataset is synthetic.

## 5. Data Quality Issues

| Issue | Proposed Solution |
|---|---|
| Only 30 clinical notes | Generate additional synthetic transcripts |
| Missing NER annotations | Annotate clinical entity spans |
| Missing reference summaries | Prepare reference summaries |
| Limited direct use of supplementary data | Use as supporting references |
| Potential data leakage | Maintain independent dataset splits |
| Unverified supplementary data provenance | Verify before use |

## 6. Mapping to Acceptance Criteria

| Acceptance Criterion | Supporting Data / Evidence |
|---|---|
| Extract diagnosis, medication and follow-up | 30 clinical test notes |
| Generate structured JSON | Expected extraction columns |
| Generate clinical summary | Clinical transcripts |
| No real patient data | Synthetic data declaration and provenance checks |
| GitHub submission | Source code and dataset documentation |

## 7. Proposed Additional Data

| Dataset Split | Records |
|---|---:|
| Synthetic training | 500 |
| Validation | 100 |
| Robustness testing | 100 |
| Acceptance testing | 30 |
| **Total** | **730** |

These are preliminary targets, not existing dataset counts.

## 8. Data Management and Privacy

- Preserve original datasets in `data/raw/`.
- Store synthetic and annotated datasets separately.
- Reserve the 30 provided notes exclusively for acceptance testing.
- Prevent data leakage between training and testing.
- Use only verified synthetic data.
- Exclude raw datasets from Git by default.

## 9. Conclusion

The primary dataset is suitable for initial acceptance testing.
Additional synthetic transcripts and entity-level annotations
are required for robust biomedical NER development.

**Status:** Initial inspection completed; supplementary verification pending.