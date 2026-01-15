# Beam/ID Recommendation (Neural Baselines)

Notebook and code for neural-network baselines on a joint beam/ID recommendation task in a dual-transmitter mmWave setting. The project contains data-loading and geometry-based feature engineering, model baselines, evaluation code, and figure generation.

## Highlights
- Primary KPI: $P(\\Delta_1 \\le 1\\,\\mathrm{dB} \\wedge \\Delta_2 \\le 1\\,\\mathrm{dB})$ where $\\Delta_k$ is regret for transmitter $k$.
- Baselines: MLP and classical models (logistic regression, random forest, extra trees).
- Generalization: location-shift evaluation via spatial GroupKFold.
- Diagnostics: failure analysis and feature-importance reporting.

## Project Structure
```
DATA/                 # Input CSVs (required)
FIGURES/              # Optional output figure directory (if you move PNGs)
REPORT/               # Existing report drafts
PRESENTATION/         # Existing slides
PROPOSAL/             # Existing proposal
notebook.ipynb        # Other notebooks
deep.ipynb            # Main analysis notebook
requirements.txt      # Python dependencies
```

## Quickstart
1. Create a Python environment.
2. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```
3. Open and run `deep.ipynb` top-to-bottom.

## Reproducibility Notes
- The notebook expects the CSV files to be present in the `DATA/` folder.
- Figures are saved as PNGs in the working directory; move them into `FIGURES/` if desired.

## Repository Description (suggested)
Neural-network baselines for joint beam/ID recommendation in dual-transmitter mmWave scenarios — feature engineering, baselines, and evaluation.

If you want a short one-line description file for GitHub's repository description field, see `DESCRIPTION.txt`.
