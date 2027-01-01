## Week 2 — Problem Definition & Data Understanding

### Objective
Understand the clinical dataset, define the NLP problem, evaluate
potential modelling approaches and identify implementation risks.

### Dataset Analysis

| Property | Result |
|---|---|
| Clinical Notes | 30 |
| Features and Reference Columns | 5 |
| Missing Values | 0 |
| Duplicate Records | 0 |
| Unique Diagnoses | 6 |
| Unique Medication Regimens | 6 |
| Unique Follow-up Intervals | 5 |
| Data Source | Synthetic |

### Problem Definition

- Named Entity Recognition (NER) for clinical information extraction.
- Token classification for identifying clinical entities.
- Structured JSON generation for data representation.
- LLM-based text generation for clinical summarization.

### Proposed Modelling Approaches

1. Rule-based extraction using clinical patterns and regular expressions.
2. Custom biomedical NER using spaCy.
3. Hybrid architecture combining NER, clinical context rules and an LLM.

### Risks Identified

- Limited dataset diversity and model overfitting.
- Incorrect clinical entity extraction.
- Medication duration and follow-up ambiguity.
- LLM hallucinations and information omission.
- Data privacy and confidentiality.
- Processing latency and computational costs.
- JSON schema compatibility.

### Week 2 Deliverables

- [Approach Note](docs/week_02/approach_note.md)
- [Risks and Open Questions](docs/week_02/risks_and_open_questions.md)
- [Dataset Analysis Notebook](notebooks/week_02_data_understanding.ipynb)
- [Week 2 Report](docs/week_02/CareBot_Week_2.pdf)

### Project Status

- [x] Problem definition
- [x] Dataset exploration
- [x] Feature and label distribution analysis
- [x] Modelling approach identification
- [x] Risk assessment
- [ ] Data preprocessing pipeline
- [ ] Model development and evaluation