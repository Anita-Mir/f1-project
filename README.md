# F1 Project
A Jupyter-notebook project comparing Lewis Hamilton's and Lando Norris's Formula 1 results since 2019, featuring pie charts, bar charts and geographical maps of podium finishes. Made as a coding class assignment.

## Purpose and Use of the Project
The purpose of this project is to explore and compare the Formula 1 podium achievements of Lewis Hamilton and Lando Norris using publicly available race-result data.

The project was created as a coding class assignment to demonstrate how Python can be used for:

- Accessing data from a public API
- Cleaning and organising Formula 1 race results
- Comparing driver performance over time
- Creating charts and geographical visualisations
- Communicating insights through interactive data visualisations

The notebooks can be used by students, Formula 1 fans, or data visualisation learners who want to investigate driver performance and experiment with Python, pandas, NumPy, Requests, and Plotly.

Results are downloaded from the [Jolpica F1 API](https://github.com/jolpica/jolpica-f1) when the notebooks are run. Because the data is retrieved live, visualisations may change as new races are added or historical data is updated.

## Notebooks

| File | What it shows |
|---|---|
| `lando_vs_lewis_podiums.ipynb` | Lewis Hamilton vs Lando Norris podiums by country from 2019 to 2026 (seasons both drivers have raced), as a bar chart and an animated world map. |
| `lando_vs_lewis_race_breakdown.ipynb` | Side-by-side pie charts of Hamilton's and Norris's race finishes since 2019: wins, second places, third places, points finishes and races without points. |

## How to run

You need Python 3.13 and [uv](https://docs.astral.sh/uv/).

```bash
git clone https://github.com/Anita-Mir/f1-project.git
cd f1-project
uv venv --python 3.13
uv pip install -r requirements.txt
```

These commands work on macOS, Linux and Windows (PowerShell). If you don't use uv, plain Python works too:

```bash
python -m venv .venv
# macOS/Linux:
source .venv/bin/activate
# Windows (PowerShell):
.venv\Scripts\Activate.ps1
pip install -r requirements.txt
```

Open the folder in VS Code (with the Python and Jupyter extensions), open a notebook, select the `.venv` kernel and choose **Run All**. The notebooks download their data when run, so an internet connection is needed.

All required packages and their versions are listed in `requirements.txt`.

## Data

Race results come from the [Jolpica F1 API](https://github.com/jolpica/jolpica-f1), an open-source, Ergast-compatible Formula 1 data service. The data is downloaded live and is not stored in this repository. Please read Jolpica's terms of use before reusing this project, and keep request volumes low (the service is free and rate limited).

Sprint races are not included in the results.

## Disclaimer

This is an unofficial student project. It is not affiliated with, endorsed by or connected to Formula 1, the FIA, any team or any driver. Formula 1, F1 and related names and marks are trademarks of their respective owners.

## How to Contribute

Contributions are welcome. To contribute:

1. Fork this repository.
2. Create a new branch for your change.

   ```bash
   git checkout -b feature/my-improvement
   ```

3. Make your changes and commit them with a clear message.

   ```bash
   git commit -m "Describe your change"
   ```

4. Push your branch to your fork.

   ```bash
   git push origin feature/my-improvement
   ```

5. Open a pull request describing what you changed and why.

## How to Cite

If you use this project, its notebooks, or adapted code in an assignment, article, presentation, or other work, please cite it as follows:

Mir Armandi, Anita. *F1 Project*. GitHub, https://github.com/Anita-Mir/f1-project.

BibTeX:

```bibtex
@misc{mirarmandi2026f1project,
  author       = {Mir Armandi, Anita},
  title        = {F1 Project},
  year         = {2026},
  publisher    = {GitHub},
  howpublished = {\url{https://github.com/Anita-Mir/f1-project}},
}
```

## Built with

- [pandas](https://pandas.pydata.org/) and [NumPy](https://numpy.org/) (BSD-3-Clause)
- [Requests](https://requests.readthedocs.io/) (Apache-2.0)
- [Plotly](https://plotly.com/python/) (MIT)
- [Jupyter](https://jupyter.org/) / ipykernel (BSD-3-Clause)

## License

The code in this repository is released under the [MIT License](LICENSE). The licence covers the code only, not the data or the Formula 1 names and marks.

## Author

Anita Mir Armandi ([@Anita-Mir](https://github.com/Anita-Mir))

