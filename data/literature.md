# MWCNT Composite Fracture Prediction — Literature Mapping (Phase 1)

## Project overview
This repository documents the literature-mapping and dataset-preparation stage of a research project on machine-learning-assisted prediction and inverse design of MWCNT-modified carbon-fibre/epoxy composites.

The initial modelling objective is to study relationships between MWCNT concentration and composite properties, with particular emphasis on Mode I fracture toughness (G_Ic) and Mode II fracture toughness (G_IIc). Other properties are tracked separately for possible future modelling.

## Current progress: literature mapping
The current literature workbook catalogues 50 papers and records:
- bibliographic details and links;
- fibre form and resin system, where available;
- MWCNT type, functionalisation and reported loading;
- processing, dispersion and placement route, where available;
- which properties each paper reports;
- concise findings and a qualitative fit-to-thesis assessment.

### Property coverage recorded in the workbook

| Property | Papers identified |
|---|---:|
| Mode I fracture toughness | 16 |
| Mode II fracture toughness | 12 |
| Interlaminar shear strength (ILSS) | 13 |
| Flexural properties | 13 |
| Tensile properties | 8 |
| Impact / CAI | 10 |
| Tg / DMA | 2 |
| Conductivity / self-sensing | 11 |
| Microwave cure | 11 |

These are paper-coverage counts, not counts of extracted experimental observations. A paper may report more than one property, so the categories overlap.

## Repository files
- `papers_inventory.csv` — paper-level literature map.
- `property_coverage_summary.csv` — property coverage counts from the workbook.
- `journal_sources.csv` — journal and publisher reference list.
- `extraction_template_with_example.csv` — row-per-observation extraction template, including the workbook's worked example.
- `MWCNT_Literature_Dataset.xlsx` — original Numbers workbook converted to Excel for convenient review.
- `DATA_EXTRACTION_GUIDELINES.md` — rules for creating the eventual ML-ready dataset.

## Data extraction status
**Status: literature mapped; experimental-value extraction in progress.**

The paper inventory identifies where target properties may be available, but most entries contain qualitative summaries or flags indicating that a property is reported. These are not substitutes for exact numerical observations.

The extraction template includes one worked example from Bakis et al. (2021): G_IIc = 952 J/m² at 0.5 wt% MWCNT, with a stated baseline of 753 J/m². This example should be checked against the original paper before it is accepted into the verified training dataset.

Do not treat qualitative statements such as “toughness increased” or percentage improvements as absolute property values unless the baseline and calculation are explicitly available and traceable.

## Planned ML workflow
1. Extract exact numerical observations from the original papers.
2. Record one row per property at each MWCNT loading.
3. Preserve units, material system, processing route, test method, sample size/standard deviation and source location.
4. Verify extracted values against the original paper.
5. Create separate datasets for G_Ic, G_IIc and other properties; do not mix unrelated target variables.
6. Perform data-quality checks and exploratory analysis.
7. Train and compare suitable forward prediction models.
8. Develop inverse design by searching for feasible MWCNT concentrations that meet a target property.
9. Evaluate generalisation with paper-level/grouped validation to reduce leakage between observations from the same publication.

## Important limitations
- A paper being marked as reporting a property does not mean its numerical values have been extracted.
- Loading basis must be distinguished (wt% in resin versus wt% in laminate, phr, or another basis).
- Different fibre architectures, matrices, functionalisation, dispersion and manufacturing routes may produce non-comparable results.
- Values from figures should be marked as digitised and retain the figure reference.
- Missing values must remain missing; they must not be replaced with zero.
- The current four-point Mode I model is a preliminary demonstration and should not be presented as validated.

## Citation and copyright note
This repository should contain bibliographic metadata, links/DOIs, the researcher's own notes and extracted data where permitted. Do not upload publisher PDFs or other copyrighted full texts unless permission or the applicable licence allows it.

## Reproducibility
Keep raw extracted values separate from cleaned/converted values. Record all unit conversions and cleaning decisions so every model observation can be traced back to its source paper and location.
