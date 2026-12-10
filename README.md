# f1-project
A Formula 1 data visualisation project comparing Lando Norris and Lewis Hamilton's podium finishes since 2019, featuring pie charts, bar charts and geographical maps of career podium achievements.
# Formula 1 podium visualisations

Jupyter notebooks that visualise Formula 1 results for Lewis Hamilton and Lando Norris, made as a coding class assignment.

## Notebooks

| File | What it shows |
| `lando_vs_lewis_podiums.ipynb` | Lewis Hamilton vs Lando Norris podiums by country since 2019-2026 (Norris's first F1 season), as a bar chart and an animated world map. |
| `lando_vs_lewis_race_breakdown.ipynb` | Side-by-side pie charts of Hamilton's and Norris's race finishes since 2019: wins, second places, third places, points finishes and races without points. |

## How to run

You need Python 3.13 and [uv](https://docs.astral.sh/uv/).

```bash
git clone https://github.com/Anita-Mir/f1-project.git
cd f1-project
uv venv --python 3.13
uv pip install ipykernel pandas numpy requests plotly nbformat
```

Open the folder in VS Code (with the Python and Jupyter extensions), open a notebook, select the `.venv` kernel and choose **Run All**. The notebooks download their data when run, so an internet connection is needed.

## Data

Race results come from the [Jolpica F1 API](https://github.com/jolpica/jolpica-f1), an open-source, Ergast-compatible Formula 1 data service. The data is downloaded live and is not stored in this repository. Please read Jolpica's terms of use before reusing this project, and keep request volumes low (the service is free and rate limited).

Sprint races are not included in the results.

## Disclaimer

This is an unofficial student project. It is not affiliated with, endorsed by or connected to Formula 1, the FIA, any team or any driver. Formula 1, F1 and related names and marks are trademarks of their respective owners.

## Built with

- [pandas](https://pandas.pydata.org/) and [NumPy](https://numpy.org/) (BSD-3-Clause)
- [Requests](https://requests.readthedocs.io/) (Apache-2.0)
- [Plotly](https://plotly.com/python/) (MIT)
- [Jupyter](https://jupyter.org/) / ipykernel (BSD-3-Clause)

## License

The code in this repository is released under the [MIT License](LICENSE). The licence covers the code only, not the data or the Formula 1 names and marks.

## Author

Anita Mir Armandi ([@Anita-Mir](https://github.com/Anita-Mir))