# Transmid — exploratory population-composition analysis code

All numerical inputs, aggregate posterior summaries and Figure 5 are withheld pending confirmation of redistribution rights. Six notebooks are retained. NB10, NB11, NB15 and NB16 require separately authorised animal-level inputs; NB17 and NB18 require separately authorised aggregate CSVs (`figures/NB17_Unmodified_Posterior_Summaries.csv` and `figures/Figure5_Calibrated_Width_Data.csv`, respectively). None of these inputs are distributed.

## Running the notebook code

Run NB17 or NB18 from this exploratory folder (or its `notebooks/` directory) after separately authorised aggregate inputs have been supplied.

To refit NB10/NB11/NB15, obtain permission for the original study records and keep those files outside the public repository. The respective notebooks expect them in the working `DATA_DIR` chosen in their setup cells:

- `NB10_PE_Original_CFU_derived.csv`: `animal_id`, `group`, `hours_post_infection`, `Cb_CFU_ml`, `CbTc_CFU_ml`, `Tc_CFU_ml`, `LB_CFU_ml` (and optional source-row columns). Early-group LB values are unavailable.
- `NB15_GI_original_selective_plate_CFU_g.csv`: `animal_id`, `day`, `group`, `sample_weight_g`, `N_Sm`, `N_SmTc`, `N_SmRfTc`, `N_SmCbTc`, `N_SmCb`, `N_SmRf`.
- NB16 expects `NB15_original_count_audit.csv`, `NB15_group_population_fractions.csv`, `NB15_donor_hierarchical_posterior.csv` inside its private `DATA_DIR`.

No individual-level template or fabricated records are supplied.

## Interpretation

The models are exploratory. PE assumes negligible spontaneous resistance-plasmid loss in Transmid-negative recipients. GI assumes shared mean donor abundance within a sampling day, with prior-sensitive donor heterogeneity. Some measured selective-plate counts violate expected biological subset relationships. Later PE target and non-target observations were not time-matched. Figure 5 segment heights are normalised posterior medians and widths show between-animal SD, *not* density curves or credible intervals. These analyses cannot independently establish Transmid acquisition rates, molecular plasmid loss, or causal resensitisation rates.

