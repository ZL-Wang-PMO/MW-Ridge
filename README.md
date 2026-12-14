# A vast outer-disc stellar structure biases the inferred mass of the Milky Way

Analysis code for the manuscript by Zheng-Long Wang, Yang Huang, Jie Wang, Wenda Li and Yi-Zhong Fan.

## Installation

Python 3.10 or later is recommended. Install the required packages and launch JupyterLab from the repository directory:

```bash
pip install -r requirements.txt
jupyter lab
```

## Data

The stellar catalogues used in this study are publicly available and should be downloaded separately. See [data/README.md](data/README.md) for the data sources and required input files.


Place the prepared input files in `data/` before running the notebooks.

## Analysis

Run the notebooks in the following order:

| Notebook | Description |
| --- | --- |
| `01_lrgb_gmm.ipynb` | Sample selection and Gaussian mixture modelling of the APOGEE LRGB stars |
| `02_mg_gmm.ipynb` | Sample selection and Gaussian mixture modelling of the LAMOST M giants |
| `03_rotation_curve_and_halo.ipynb` | Jeans rotation curves, dark matter halo fits, Fig. 3 and Table 1 |
| `04_figures.ipynb` | Figs. 1–2 and Extended Data Figs. 1–5 |

Run each notebook in a separate kernel. The first two notebooks update the sample flags in the input catalogues; use writable copies and preserve the original row order.

If necessary, set `PROJECT_DIR` in the configuration cell of each notebook.

## Output

Numerical results and figures are saved in `results/` and `figures/`, respectively. Both directories are created automatically.

The numerical outputs include GMM membership probabilities, fitted velocity moments, bootstrap samples, Jeans rotation curves and halo posterior chains.

| Figure | Output file |
| --- | --- |
| Fig. 1 | `figures/fig1.pdf` |
| Fig. 2 | `figures/fig2.pdf` |
| Fig. 3 | `figures/fig3.pdf` |
| Extended Data Fig. 1 | `figures/ED1.pdf` |
| Extended Data Fig. 2 | `figures/ED2.pdf` |
| Extended Data Fig. 3 | `figures/ED3.pdf` |
| Extended Data Fig. 4 | `figures/ED4.pdf` |
| Extended Data Fig. 5 | `figures/ED5.pdf` |

The numerical results for Table 1 are saved in:

`results/rotation_curve/thin_rgb/halo/table1_mass_and_chi2.csv`

## GMM membership

The membership tables contain Gaia DR3 source IDs, parent-catalogue row indices and posterior membership probabilities.

Stars with P(ridge) > 0.6 are classified as ridge stars, and those with P(ridge) < 0.4 as background stars. The remaining stars are labelled as ambiguous. The ambiguous label does not represent an additional Gaussian component.

## Attribution

Third-party data retain their original licensing and attribution terms. The corresponding references and data sources are listed in [data/README.md](data/README.md).
