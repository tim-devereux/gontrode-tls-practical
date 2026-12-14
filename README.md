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

In Colab the notebooks read them from a folder called `gontrode` in your
Google Drive, which the data cell connects to when it is run. If the folder
was shared with you, add a shortcut to it in *My Drive* first.

Elsewhere, put the files in a folder `data` next to the notebooks, or set the
environment variable `GONTRODE_DATA` to the folder that holds them.

## Running

The notebooks are written for Google Colab and install what they need in
their first cells. Locally, `pip install sylva-rs plotly pandas matplotlib`
covers the main requirements.
