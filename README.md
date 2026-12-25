
# MWCNT Fracture Prediction ML

**Literature-Guided Machine Learning for Fracture Toughness Prediction in MWCNT-Modified Composites**

![Python](https://img.shields.io/badge/Python-3.x-blue)
![Machine Learning](https://img.shields.io/badge/Domain-Machine%20Learning-green)
![Research](https://img.shields.io/badge/Project-Research%20Prototype-orange)
![Google Colab](https://img.shields.io/badge/Platform-Google%20Colab-yellow)

A computational materials research project investigating the relationship between multi-walled carbon nanotube (MWCNT) concentration, composite material characteristics, processing conditions and interlaminar fracture toughness.

The project combines literature-derived experimental data, machine-learning regression, publication-level validation, exploratory inverse modelling and an interactive prediction interface.

**Research internship:** IIT Mandi  
**Research supervisor:** Dr. Himanshu Pathak  
**Research domain:** AI/ML in composite materials and fracture mechanics

---

## Table of Contents

- [Project Overview](#project-overview)
- [Research Motivation](#research-motivation)
- [Research Objectives](#research-objectives)
- [Project Features](#project-features)
- [Repository Structure](#repository-structure)
- [Dataset](#dataset)
- [Input Features and Target Variables](#input-features-and-target-variables)
- [Machine Learning Methodology](#machine-learning-methodology)
- [Inverse Modelling](#inverse-modelling)
- [Interactive Prediction Interface](#interactive-prediction-interface)
- [Model Validation and Results](#model-validation-and-results)
- [Installation and Execution](#installation-and-execution)
- [Technologies Used](#technologies-used)
- [Limitations](#limitations)
- [Future Scope](#future-scope)
- [References](#references)
- [Acknowledgements](#acknowledgements)

---

## Project Overview

This project explores whether machine-learning models trained on published experimental observations can estimate the fracture toughness of MWCNT-modified composite materials.

The workflow begins with structured literature extraction and proceeds through data preprocessing, exploratory data analysis, regression modelling, publication-level validation and interactive prediction.

The primary fracture properties investigated are:

- **G_Ic:** Mode I critical energy release rate (opening-mode fracture toughness).
- **G_IIc:** Mode II critical energy release rate (sliding-mode fracture toughness).

The broader dataset also includes interlaminar shear strength, tensile properties, flexural strength, compression-after-impact strength and impact damage area.

The project investigates both forward and inverse modelling:

| Modelling approach | Input | Output |
|---|---|---|
| Forward prediction | MWCNT concentration and material descriptors | Estimated fracture toughness |
| Exploratory inverse search | Desired toughness and material descriptors | Candidate MWCNT concentration |
| Proposed normalized modelling | Concentration and material descriptors | Toughness ratio relative to a neat control |

The current implementation is a research prototype. Predictions are intended for exploratory analysis and hypothesis generation, not direct engineering design or experimentally confirmed material optimisation.

---

## Research Motivation

Delamination is an important failure mechanism in fibre-reinforced polymer composites. The resistance of a laminate to interlaminar crack growth depends on its matrix, reinforcement, interfacial properties and manufacturing conditions.

MWCNT modification offers a potential route to influencing fracture behaviour through mechanisms such as:

- Crack bridging.
- Nanotube pull-out.
- Crack deflection.
- Changes in matrix and interfacial energy dissipation.

However, the effect of MWCNT addition is not determined by concentration alone. Dispersion, functionalisation, matrix chemistry, reinforcement architecture and processing can all influence the measured response.

Published studies also differ in their experimental methods, concentration definitions and specimen configurations. These differences make direct comparison challenging.

This project investigates how machine learning can be used to organise and model such heterogeneous observations while explicitly acknowledging the limitations of small literature-derived datasets.

---

## Research Objectives

1. Construct a structured, traceable dataset from published research on MWCNT-modified composites.
2. Identify relevant material, processing and experimental descriptors for machine-learning prediction.
3. Establish concentration-only regression baselines.
4. Develop multivariable models for Mode I and Mode II fracture toughness.
5. Compare regression algorithms using publication-level validation.
6. Investigate numerical inverse search for candidate MWCNT concentrations corresponding to a target toughness.
7. Develop an interactive interface for material selection and exploratory prediction.
8. Identify limitations and future opportunities for normalized targets, uncertainty estimation and physics-informed modelling.

---

## Project Features

### Implemented workflow

- Excel-based literature dataset with structured property and material fields.
- Separate dataset and paper-metadata sheets.
- Data filtering and numerical preprocessing.
- Categorical feature encoding within machine-learning pipelines.
- Initial linear, polynomial and Gaussian process regression demonstrations.
- Multivariable regression model comparison.
- Leave-one-paper-out validation.
- Separate fitted Mode I and Mode II prediction pipelines.
- Interactive Google Colab prediction interface.
- Material and processing selection through dropdown inputs.
- Concentration selection and exploratory response plots.
- Preliminary bounded inverse-search methodology.
- Research report and reproducible notebook workflow.

### Planned enhancements

- Matched neat-laminate toughness ratio modelling.
- Calibrated prediction intervals.
- More detailed publication-level error analysis.
- Expanded material-combination support checks.
- Integrated inverse-design interface.
- Independent experimental validation.
- Additional physics-informed modelling approaches.

---

## Repository Structure

Suggested organisation of the repository:

```text
MWCNT-Fracture-Prediction-ML/
│
├── README.md
├── requirements.txt
│
├── data/
│   ├── MWCNT_dataset_clean.xlsx
│   ├── processed/
│   └── literature/
│
├── notebooks/
│   ├── 01_data_preprocessing.ipynb
│   ├── 02_exploratory_analysis.ipynb
│   ├── 03_baseline_regression.ipynb
│   ├── 04_model_comparison.ipynb
│   ├── 05_fracture_prediction.ipynb
│   └── 06_interactive_interface.ipynb
│
├── models/
│
├── results/
│   ├── validation_metrics/
│   └── figures/
│
└── reports/
    └── MWCNT_Research_Report.docx
```

The structure separates raw literature data, processed observations, model development, validation results and research documentation.

---

## Dataset

The dataset was assembled from published research on CNT-modified composite materials.

### Dataset summary

| Dataset component | Count |
|---|---:|
| Raw workbook observations | 270 |
| Paper records in workbook | 29 |
| Prepared V5 observations | 117 |
| Mode I observations | 15 |
| Mode II observations | 14 |
| Papers represented in Mode I subset | 5 |
| Papers represented in Mode II subset | 5 |

The raw workbook and prepared modelling dataset are distinct. Not every extracted observation is eligible for every model.

### Prepared property distribution

| Mechanical property | Observations |
|---|---:|
| CAI strength | 24 |
| Flexural strength | 21 |
| Impact damage area | 20 |
| G_Ic | 15 |
| G_IIc | 14 |
| ILSS | 9 |
| Tensile modulus | 7 |
| Tensile strength | 7 |
| **Total** | **117** |

### Workbook organisation

The Excel workbook contains two principal sheets:

#### Dataset

Stores individual experimental observations, including:

- Paper identifier and publication year.
- MWCNT concentration and concentration unit.
- Mechanical property and measured value.
- Property unit.
- Matrix material.
- Reinforcement.
- Manufacturing method.
- Test method.
- Temperature, where available.
- CNT treatment information.
- Source location and extraction method.
- Verification status and notes.

#### Papers

Stores bibliographic information associated with the extracted observations, including paper identifiers, titles, authors, publication years and available DOI information.

### Data preparation principles

- Preserve distinct experimental conditions as separate observations.
- Retain publication identifiers for grouped validation.
- Separate absolute property values from percentage changes.
- Exclude incompatible or unsuitable observations.
- Avoid inventing missing experimental values.
- Preserve unspecified CNT treatment as unspecified.
- Maintain consistency in target units and material scope.

The dataset is intended to support reproducible research. The current model uses the supplied literature-derived values; it does not claim a new independent audit of every original publication.

---

## Input Features and Target Variables

### Model inputs

The fracture prediction models use six input features.

| Feature | Type | Description |
|---|---|---|
| MWCNT_Concentration | Numerical | Nanotube loading |
| Matrix_Material | Categorical | Polymer matrix or resin category |
| Reinforcement | Categorical | Fibre reinforcement type |
| Manufacturing_Method | Categorical | Composite fabrication route |
| Test_Method | Categorical | Experimental testing method |
| CNT_Treatment | Categorical | Reported nanotube treatment |

### Primary targets

| Target | Description | Unit |
|---|---|---|
| G_Ic | Mode I critical energy release rate | kJ/m² |
| G_IIc | Mode II critical energy release rate | kJ/m² |

Mode I is associated with opening of crack faces, while Mode II is associated with in-plane sliding.

### Additional dataset properties

- ILSS — Interlaminar shear strength.
- Tensile strength.
- Tensile modulus.
- Flexural strength.
- CAI strength — Compression-after-impact strength.
- Impact damage area.

These properties are included in the broader literature dataset but are not interchangeable with fracture toughness.

---

## Machine Learning Methodology

### 1. Data preparation

The workflow uses pandas and NumPy to load the Excel workbook, inspect the data, convert numerical fields and prepare eligible observations.

### 2. Exploratory data analysis

Exploratory analysis considers:

- Property distribution.
- Concentration ranges.
- Material and processing coverage.
- Publication-level representation.
- Available neat-control comparisons.
- Feature importance and model behaviour.

### 3. Initial regression demonstration

An early four-point Mode I example was used to establish the mechanics of forward prediction and bounded inverse search.

| MWCNT concentration (wt%) | G_Ic (kJ/m²) |
|---:|---:|
| 0.0 | 0.94 |
| 0.5 | 1.17 |
| 1.0 | 1.13 |
| 1.5 | 1.10 |

These values were supplied through the supervisor's slides and are separate from the expanded literature dataset.

The following models were demonstrated:

- Linear Regression.
- Polynomial Regression.
- Gaussian Process Regression.

At 0.75 wt%, the recorded predictions were:

| Model | Predicted G_Ic (kJ/m²) |
|---|---:|
| Linear Regression | 1.085 |
| Polynomial Regression | 1.16625 |
| Gaussian Process Regression | 1.17836 |

These are demonstration predictions, not validation scores.

### 4. Multivariable regression

The expanded workflow compares:

- Mean baseline.
- Ridge Regression.
- Random Forest Regression.
- Extra Trees Regression.

Numerical and categorical preprocessing is combined with regression using scikit-learn pipelines and ColumnTransformer.

Separate final pipelines are fitted for G_Ic and G_IIc to preserve the distinction between fracture modes.

### 5. Publication-level validation

Leave-one-paper-out validation is used to evaluate generalisation across publications.

For each fold:

1. Select one paper as the validation group.
2. Exclude all observations from that paper from training.
3. Fit preprocessing and the regression model using the remaining papers.
4. Predict the held-out observations.
5. Repeat for each publication.
6. Calculate aggregate evaluation metrics.

This reduces the risk of leakage that can arise when closely related observations from the same paper are randomly divided between training and testing.

### Workflow

```text
Published Research
        |
        v
Structured Excel Dataset
        |
        v
Data Cleaning and Preparation
        |
        v
Exploratory Data Analysis
        |
        v
Feature Preprocessing
        |
        v
Regression Model Comparison
        |
        v
Leave-One-Paper-Out Validation
        |
        v
Separate Mode I and Mode II Pipelines
        |
        +-------------------------+
        |                         |
        v                         v
Interactive Prediction     Exploratory Inverse Search
```

---

## Inverse Modelling

The inverse modelling objective is to identify candidate MWCNT concentrations corresponding to a desired fracture toughness.

### Forward problem

```text
Concentration + Material Features → Predicted Toughness
```

### Inverse problem

```text
Desired Toughness + Material Features → Candidate Concentration
```

The preliminary inverse routine evaluates a bounded concentration grid and selects the candidate that minimises the difference between the predicted and desired toughness.

Mathematically:

\[
c^* = \underset{c \in C}{\operatorname{argmin}}
\left|\hat{G}(c,\mathbf{x})-G_{\text{target}}\right|
\]

Where:

- \(c\) is the MWCNT concentration.
- \(C\) is the bounded concentration search space.
- \(\mathbf{x}\) represents fixed material and processing features.
- \(\hat{G}\) is the forward-model prediction.
- \(G_{\text{target}}\) is the desired fracture toughness.

The initial demonstration used a concentration range of 0–1.5 wt%.

### Important considerations

- The inverse problem may have multiple solutions.
- A requested toughness may be outside the predicted response range.
- The selected concentration depends on forward-model accuracy.
- A numerical optimum is not necessarily a physical optimum.
- Candidate concentrations require experimental validation.

### Proposed normalized target

A future extension is to predict the toughness ratio relative to a matched neat laminate:

\[
R = \frac{G_{\text{modified}}}{G_{\text{neat}}}
\]

Percentage improvement can then be expressed as:

\[
\Delta G(\%) = 100(R-1)
\]

This requires matched control observations and separate model training and validation. It is not yet an established output of the current absolute-toughness models.

---

## Interactive Prediction Interface

The Google Colab interface uses ipywidgets to make model predictions accessible without editing the underlying code for each query.

### Interface inputs

- Fracture mode: G_Ic or G_IIc.
- MWCNT concentration.
- Matrix material.
- Reinforcement.
- Manufacturing method.
- Test method.
- CNT treatment.

### Interface outputs

- Predicted fracture toughness.
- Property unit.
- Selected model information.
- Training-data coverage information.
- Concentration-response plots.
- Input-support warnings.

The latest exploratory visualisation compares Mode I and Mode II predictions across a range of concentrations while holding the selected material descriptors fixed.

### Resin-system selection

The interface includes a descriptive Lapox ARL-135 / AH-337 resin-system selector.

The specific resin–hardener identity is not an independent feature of the current trained models. Predictions depend on the matrix category and other model inputs. The selector provides material context rather than a separately learned resin-specific effect.

### Interpretation

The response curves represent model predictions, not measured experimental results. A model may produce a value for an input combination that is poorly represented in the training data.

Future interface improvements include:

- Full material-combination support checks.
- Matched-control toughness ratios.
- Calibrated 95% prediction intervals.
- Integrated inverse concentration search.
- Target mismatch and alternative candidate reporting.

---

## Model Validation and Results

### Evaluation metrics

The project uses:

- **MAE:** Mean Absolute Error.
- **RMSE:** Root Mean Squared Error.
- **R²:** Coefficient of Determination.

MAE and RMSE are expressed in the same unit as the target property. R² is dimensionless and may be negative when predictions perform poorly relative to the mean reference.

### Reported fracture-model results

| Target | Model | Papers | MAE | RMSE | R² |
|---|---|---:|---:|---:|---:|
| G_Ic | Extra Trees | 5 | 0.1878 | 0.2872 | -0.2167 |
| G_IIc | Extra Trees | 5 | 0.9022 | 1.3666 | -0.1554 |

MAE and RMSE are in kJ/m².

### Comparison with mean baseline

| Target | Mean baseline MAE | Extra Trees MAE |
|---|---:|---:|
| G_Ic | 0.2210 | 0.1878 |
| G_IIc | 1.1753 | 0.9022 |

Extra Trees achieved lower reported MAE than the mean baseline for both fracture targets.

However, the negative R² values indicate limited predictive performance on held-out observations. The results should not be interpreted as evidence of a validated engineering prediction system.

The small number of independent publications and differences between experimental systems remain major constraints.

---

## Installation and Execution

### Option 1: Google Colab

1. Open the relevant notebook in Google Colab.
2. Upload the Excel dataset or mount Google Drive.
3. Update the dataset path in the loading cell.
4. Run the preprocessing cells.
5. Run the model comparison and validation cells.
6. Fit the separate fracture models.
7. Run the interactive interface cells.

Example dataset loading:

```python
import pandas as pd

file_path = "/content/MWCNT_dataset_clean.xlsx"

dataset = pd.read_excel(
    file_path,
    sheet_name="Dataset"
)

papers = pd.read_excel(
    file_path,
    sheet_name="Papers"
)
```

### Option 2: Local execution

Clone the repository:

```bash
git clone <repository-url>
cd <repository-folder>
```

Create a virtual environment:

```bash
python -m venv .venv
```

Activate it on macOS or Linux:

```bash
source .venv/bin/activate
```

Install dependencies:

```bash
pip install pandas numpy scikit-learn matplotlib openpyxl ipywidgets jupyter
```

Launch Jupyter:

```bash
jupyter notebook
```

Open the notebook and update the dataset path for your local environment.

### Prediction workflow

The final fracture pipelines are stored separately by property:

```python
fracture_models["G_Ic"]
fracture_models["G_IIc"]
```

The interface constructs a one-row DataFrame containing the six input features and passes it to the selected pipeline.

The notebook must complete preprocessing and model fitting before the prediction interface is used.

---

## Technologies Used

| Technology | Purpose |
|---|---|
| Python | Core programming language |
| pandas | Dataset loading and manipulation |
| NumPy | Numerical operations |
| scikit-learn | Regression, preprocessing and validation |
| Matplotlib | Data visualisation |
| openpyxl | Excel workbook access |
| ipywidgets | Interactive prediction interface |
| Google Colab | Notebook execution and experimentation |
| Git and GitHub | Version control and research documentation |

---

## Limitations

1. **Small fracture datasets:** The current Mode I and Mode II subsets contain 15 and 14 observations respectively.
2. **Limited independent publications:** Each fracture target is represented by five papers.
3. **Experimental heterogeneity:** Resin chemistry, reinforcement, testing and processing differ across studies.
4. **Concentration basis:** Weight percentages may refer to different material bases.
5. **Incomplete material descriptors:** CNT geometry, dispersion quality and detailed resin chemistry are not fully represented.
6. **Prediction support:** An accepted input combination may not have sufficient training-data support.
7. **Limited generalisation:** Negative held-out R² values indicate weak predictive performance.
8. **Inverse uncertainty:** Candidate concentrations inherit the errors and limitations of the forward model.
9. **No experimental confirmation:** The model does not establish a physically validated optimum.

This project should be used for research exploration and methodology development, not as a substitute for material qualification or structural design testing.

---

## Future Scope

### Dataset development

- Expand the number of independent fracture studies.
- Include additional material and processing descriptors where available.
- Standardise concentration bases and property units.
- Record matched neat-control measurements.
- Maintain versioned datasets and extraction metadata.

### Model development

- Compare absolute toughness and normalized toughness-ratio targets.
- Evaluate per-publication prediction errors.
- Investigate uncertainty estimation and prediction-interval coverage.
- Compare additional regression approaches where supported by dataset size.
- Evaluate models on independent experimental datasets.

### Interface development

- Add a fully integrated inverse prediction workflow.
- Display candidate concentrations and target mismatch.
- Identify unsupported material combinations.
- Show empirically evaluated prediction intervals.
- Provide clearer comparisons between Mode I and Mode II responses.

### Physics-based extensions

Potential future research directions include:

- Finite Element Analysis (FEA).
- Physics-Informed Neural Networks (PINNs).
- Hybrid physics–machine-learning approaches.
- Generative modelling, where justified by the research question and available data.

These approaches are proposed extensions and are not completed components of the current implementation.

---

## References

Selected literature informing the research methodology:

1. Bakis et al. (2021). *Mechanical Properties of the Carbon Nanotube Modified Epoxy–Carbon Fiber Unidirectional Prepreg Laminates*. Polymers.  
   DOI: https://doi.org/10.3390/polym13050770

2. Borowski et al. (2015). *Interlaminar Fracture Toughness of CFRP Laminates Incorporating Multi-Walled Carbon Nanotubes*. Polymers.  
   DOI: https://doi.org/10.3390/polym7061020

3. Quan et al. (2018). *Enhancing mode-I and mode-II fracture toughness of epoxy and carbon fibre reinforced epoxy composites using multi-walled carbon nanotubes*. Materials & Design.  
   DOI: https://doi.org/10.1016/j.matdes.2018.01.051

4. Karapappas et al. (2009). *Enhanced Fracture Properties of Carbon Reinforced Composites by the Addition of Multi-Wall Carbon Nanotubes*. Journal of Composite Materials.  
   DOI: https://doi.org/10.1177/0021998308097735

5. Ali et al. (2021). *Fabrication and Thermo-Electro and Mechanical Properties Evaluation of Helical Multiwall Carbon Nanotube-Carbon Fiber/Epoxy Composite Laminates*. Polymers.  
   DOI: https://doi.org/10.3390/polym13091437

Additional bibliographic records are maintained in the dataset's Papers sheet and the research report.

---

## Research Documentation

The accompanying research report documents:

- Introduction and research motivation.
- Literature review.
- Composite materials and fracture mechanics.
- Research gap and objectives.
- Dataset creation and preprocessing.
- Machine-learning methodology.
- Inverse modelling.
- Results and discussion.
- Interactive prediction interface.
- Limitations and future scope.

---

## Acknowledgements

I would like to thank Dr. Himanshu Pathak for his supervision and guidance throughout this research internship at IIT Mandi. I am also grateful to Paritosh Sharma, PhD candidate, for his guidance and support during the project.

The project acknowledges the published researchers whose experimental studies provide the foundation for the literature-derived dataset and the open-source scientific Python community whose tools support the computational workflow.

---

## Project Status

**Active research prototype**

The project currently focuses on reproducible literature-based fracture toughness prediction, publication-level validation and exploratory inverse modelling. Further dataset expansion, uncertainty estimation and experimental validation are planned.
