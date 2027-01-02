# Thok Naath NLP Research

**Community-led data validation for reliable English–Thok Naath machine translation**

Research and development by Buay John Jock Chuol (Mattit John).

Thok Naath (Nuer, ISO 639-3: `nus`) is spoken primarily in South Sudan and Ethiopia. This project develops language resources and tools for translation between English and Thok Naath, with a community-driven process for collecting, correcting and validating data.

The long-term goal is to enable a Nuer-speaking grandmother who cannot read or write to hold a natural, two-way spoken conversation with somebody who does not understand Nuer. It is also to enable vulnerable people to communicate their needs and grievances directly to humanitarian workers, in their own language, without an intermediary speaking on their behalf.

## Current work

The underlying application is under development. This public repository documents its research approach without distributing its private production code, contributor records, audio or third-party corpora.

| Component | Current state |
|---|---|
| English–Thok Naath reference data | The development app can look up 2,656 credited Tatoeba pairs covering 2,237 English sentence IDs. Trainers can review these pairs. |
| Contributor access | Applicants report their primary dialect and rate speaking and reading separately. They can translate while awaiting approval to contribute or review. Tests with synthetic documents verified metadata removal and restricted access to the review copies. |
| Bilingual review workflow | Implemented accept, correct, flag and skip actions; independent peer review, alternative proposals and decision history. |
| Data validation | Implemented consensus rules scoped to meaning and dialect, with stronger agreement requirements for everyday vocabulary. |
| Training eligibility | Implemented separation of source material, proposed corrections and canonical translations; checks for attribution, consent and grouped evaluation splits. |
| Model development | Prototype neural translation and speech recognition training pipelines implemented; real-world performance has not yet been established. |
| Additional corpora | An index of 191,044 NaathNLP conversational rows supports exact lookup in both directions. The separate parallel corpus remains under consideration. |
| Speech synthesis | A longer-term objective, not a completed capability. |

The [research progress log](docs/research-progress.md) records verified milestones and their limits. A tester reached Translate on a physical phone. In the iPhone simulator, an administrator reviewed a sample document and approved an applicant. A new applicant kept their chosen dialect and gained access to vocabulary after approval. Further checks covered account switching and fresh consent after withdrawal. A separate test of the temporary service followed one sample account from registration through approval and promotion to administrator. The development app now uses the same folded N at launch and sign-in. Physical phone checks remain open for the startup transition with Reduce Motion enabled, source credits and the full approval process.

## Language-data workflow

```mermaid
flowchart TD
    A["Credited reference sources / volunteer contributions"] --> B["Preserve original and provenance"]
    B --> C["Fluent bilingual review"]
    C --> D["Accept or propose a correction"]
    C --> E["Flag or skip for later review"]
    D --> F["Independent peer review"]
    F --> G{"Sufficient agreement?"}
    G -->|"No"| H["Retain alternatives and continue review"]
    H --> F
    G -->|"Yes"| I["Validated candidate for a meaning and dialect"]
    I --> J["Check attribution, consent and eligibility"]
    J --> K["Grouped train/evaluation split"]
    K --> L["Model training and held-out evaluation"]
```

The diagram represents the logical workflow, not a screenshot or measured deployment result. A first review is not equivalent to final production approval. Multiple legitimate translations can coexist.

## Research question

Does structured native-speaker correction and independent review improve English–Thok Naath machine translation compared with using the same sentence pairs before review? How much additional improvement does a further independent review deliver relative to the reviewer effort?

The proposed experiment compares matched raw, first-corrected and independently reviewed data while holding training configuration and evaluation material constant. The evaluation will examine meaning preservation, negation, numbers and units, naturalness, legitimate dialect variation, character-level similarity, coverage and reviewer effort.

See the [proposed research protocol](docs/research-protocol.md), [review rubric](docs/review-rubric.md) and [illustrative data structure](examples/example-review-record.json). These are research plans and documentation, not reported experimental outcomes.

## Data sources and governance

- [Tatoeba](https://tatoeba.org): public collaborative reference sentences, with source-specific attribution and licence requirements.
- Tajnaam (2026), [English-Nuer (Thok Naath) Conversational Parallel Corpus](https://huggingface.co/datasets/NaathNLP/eng_nuer_open_corpus), NaathNLP on Hugging Face. The [published licence](https://creativecommons.org/licenses/by-nc-sa/4.0/) is CC BY-NC-SA 4.0. The project has separate permission for app use. This lookup adds no training examples.
- The [NaathNLP parallel corpus](https://huggingface.co/datasets/NaathNLP/english_nuer_parallel_translations) is a separate candidate for future assessment.
- Newly contributed material: collected with informed participation, attribution and consent appropriate to its intended research use.

Raw reference text is preserved separately from corrections and review outcomes. Original orthographic distinctions and source credits are retained. No identifiable humanitarian narratives, private contributor information, recordings, training weights or source corpora are included here. Any future research release will be subject to applicable rights, consent and ethical review.

## Community engagement

NaathCampus is a related, independent educational initiative teaching mathematics in Thok Naath through culturally familiar examples. It demonstrates a practical need for accessible technical knowledge in Nuer and provides insight into community language needs.

- [NaathCampus on TikTok](https://www.tiktok.com/@naathcampus)
- [NaathCampus on YouTube](https://www.youtube.com/@NaathCampus)

## Status

This is a public research work sample documenting existing engineering work and a proposed evaluation methodology as of December 2026. Dataset validation, recruitment and formal efficacy evaluation are ongoing or planned; this repository does not claim validated model accuracy or a public release of the underlying app.
