# Transmid Bayesian resensitisation analysis - code-only release

Bayesian analysis code for the relative reduction in carbenicillin resistance (delta T) in gastrointestinal (GI) and peritoneal (PE) mouse models, with exploratory population-composition analysis code.

## Contents
- `notebooks/`: NB05 primary analysis notebook.
- `models/`: GI and PE Stan models.
- `data/README.md`: required input schema; no numerical observations.
- `Transmid_Population_Composition_Public/`: six exploratory notebooks and input documentation.

## Data access and reproducibility
All individual-animal numerical inputs, aggregate results, figure source tables and Figure 5 are withheld pending confirmation of redistribution rights. No fabricated inputs are supplied. Obtain separately authorised inputs before running notebooks. See the data and exploratory README files. Run notebooks sequentially; install dependencies as instructed. This code-only archive cannot reproduce numerical results without the required inputs. Do not commit input data or generated outputs.

## Interpretation
Delta T is a selective-culture-derived index, not a molecular gene-cleavage rate. Later PE observations were not time matched. Exploratory models do not establish causal resensitisation rates.

## Licence
The MIT licence applies to the original analysis code only, not the underlying animal-study data or derived results. Original study records and complete construct sequences are not distributed.
