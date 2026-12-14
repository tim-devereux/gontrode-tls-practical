# Gontrode TLS practical

Two teaching notebooks on forest structure from terrestrial laser scanning,
using a 150 m by 30 m transect through the Aelmoeseneie forest at Gontrode
(Ghent University) and the [Sylva](https://uq-eorc.github.io/Sylva/) library.

| Notebook | Content | |
|---|---|---|
| `01_practical_scan_design.ipynb` | Terrain, canopy height, stem map and vertical profile from the March 2023 scan, then the same analysis on a cloud from half the scan positions. | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/tim-devereux/gontrode-tls-practical/blob/main/01_practical_scan_design.ipynb) |
| `02_coursework_change.ipynb` | Change between March 2023 and March 2026: alignment, tree matching, diameter increments and canopy height change. | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/tim-devereux/gontrode-tls-practical/blob/main/02_coursework_change.ipynb) |

## Data

The point clouds are not in this repository. Each notebook needs two of
these files:

- `gontrode_2023_15m_grid.laz`
- `gontrode_2023_30m_grid.laz`
- `gontrode_2026_15m_grid.laz`

Paste the download links you were given into `URLS` in the data cell of the
notebook, and the cell fetches the files when it is run.

To use local copies instead, put them in a folder and set the environment
variable `GONTRODE_DATA` to that folder before starting Jupyter.

## Running

The notebooks are written for Google Colab and install what they need in
their first cells. Locally, `pip install sylva-rs plotly pandas matplotlib`
covers the main requirements.
