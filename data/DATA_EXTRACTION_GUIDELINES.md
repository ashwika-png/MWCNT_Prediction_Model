# Experimental Data Extraction Guidelines

## One row = one experimental observation
Create a separate row for each reported property at each MWCNT concentration and relevant material/process condition. Do not put several concentrations or property values into one cell.

## Required fields
- Paper_ID
- DOI_or_Link
- Year
- MWCNT_Concentration
- Concentration_Unit
- Concentration_Basis (e.g. wt% in resin, wt% in laminate, phr)
- Property (G_Ic, G_IIc, ILSS, Tensile strength, Tensile modulus, Flexural strength, CAI strength, Impact damage area, Other)
- Property_Value
- Property_Unit
- Fibre_Form / Architecture
- Fibre_Type
- Resin_Matrix
- MWCNT_Type
- Functionalisation
- Dispersion_Method
- Placement_Route
- Manufacturing_or_Cure_Route
- Test_Standard
- Initiation_or_Propagation (where applicable)
- Baseline_Value and Baseline_Unit (if reported)
- Standard_Deviation
- Sample_Size
- Source_Location (page, table, figure, or results paragraph)
- Extraction_Method (table, text, graph digitisation, supplementary file)
- Verification_Status
- Notes

## Data integrity rules
1. Preserve the value and unit exactly as reported in the source.
2. If converting units, retain both the original and converted value/unit.
3. Never treat missing information as zero.
4. Do not assume wt% in resin equals wt% in laminate.
5. Keep phr, wt%, volume fraction and other loading bases distinct unless a justified conversion is possible.
6. Distinguish Mode I, Mode II, mixed-mode, translaminar and other fracture parameters.
7. Distinguish initiation toughness from propagation toughness.
8. Record whether the value is a mean, individual specimen result, range, or percentage change.
9. Mark graph-digitised values and record the figure and digitisation method.
10. Verify each observation against the original paper before marking it verified.
11. Avoid duplicate observations when the same dataset is reported in multiple papers.
12. Keep different target properties in separate modelling tasks.

## Derived values
If only a percentage improvement and a valid baseline are available, a derived value may be calculated only when the comparison is unambiguous. Store the original reported percentage and baseline, mark the absolute value as derived, and document the formula. Do not silently infer absolute values from vague qualitative summaries.
