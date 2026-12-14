Heusler Alloys: Exploratory Data Analysis
Project Overview
This project presents an Exploratory Data Analysis (EDA) of a dataset
containing Full-Heusler, Half-Heusler, and Inverse-Heusler alloys. It
explores structural, electronic, and magnetic properties and
investigates patterns related to material stability using Python and
data visualization.
Research Questions
1. Is material stability associated with the type of Heusler alloy?
2. Is there a relationship between valence electron count and magnetic
   moment?
3. Do stable and unstable materials have different formation-energy
   distributions?
4. Is crystal structure associated with material stability?
Dataset
The original dataset contains 1,153 records and 12 columns,
including chemical formula, Heusler type, valence electron count,
crystal structure, lattice constant, tetragonality, formation energy,
Fermi-level polarization, band-gap width, stability, magnetic moment
(mu_b), and saturation magnetic moment.

Dataset source: Heusler Alloy Dataset on
Kaggle

The dataset is attributed in the project description to collaborators at
the Center for Materials for Information Technology (MINT), University
of Alabama.
Data Cleaning and Preparation
The initial inspection identified 81 records with at least one missing
value:
- 72 triclinic records had missing calculated properties,
  including formation energy, Fermi-level polarization, band-gap
  width, stability, and saturation magnetic moment. These records also
  included non-positive lattice constants.
- 9 additional C1b records had missing band-gap-width values,
  while their other properties were available.
For the analyses in this notebook, the 72 triclinic records were
excluded because of their extensive missing calculated properties and
data-quality concerns. The nine C1b records were retained because their
other properties were available; their missing band-gap values were not
imputed.

The capitalization of the structure category tetragonal was
standardized to Tetragonal.

The resulting analysis dataset contains 1,081 records. Final checks
found no duplicate rows and no zero or negative lattice constants in the
retained records.

These are project-specific data-preparation decisions. The exclusion
does not imply that triclinic structures are inherently invalid.
Analysis and Visualizations
The notebook includes:
- Descriptive statistics for numerical properties.
- Histograms to examine numerical-property distributions.
- A stacked bar chart comparing stability percentages across Heusler
  types.
- A scatter plot exploring valence electron count versus magnetic
  moment.
- A boxplot comparing formation-energy distributions for stable and
  unstable materials.
- A stacked bar chart comparing stability percentages across crystal
  structures.
Main Findings
The exploratory analysis suggests the following patterns within the
retained dataset:
- Full-Heusler alloys have the highest proportion of stable records
  among the three Heusler types.
- The scatter plot does not show a clear simple linear relationship
  between valence electron count and magnetic moment.
- Stable and unstable records show clearly different formation-energy
  distributions. Stable records generally have negative formation
  energies, while unstable records generally have positive formation
  energies.
- Stability proportions differ across crystal structures. D022 and L21
  show higher stable proportions than the other structures in this
  dataset.
These are exploratory observations and describe associations in the
analyzed data; they do not establish causal relationships.
Tools and Libraries
- Python
- Jupyter Notebook
- pandas
- Matplotlib
- Plotly Express (imported in the notebook)
