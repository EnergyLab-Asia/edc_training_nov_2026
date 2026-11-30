<p align="left">
  <img src="logos/01_uk_international_development.png" alt="UK International Development" height="60">
  &nbsp;&nbsp;&nbsp;&nbsp;
  <img src="logos/02_energylab.png" alt="EnergyLab" height="60">
  &nbsp;&nbsp;&nbsp;&nbsp;
  <img src="logos/03_innovate_for_impact.png" alt="Innovate for Impact" height="60">
</p>

# EDC Training, November 2026: Power System Modelling with PyPSA

**Developed by Innovate for Impact**

These hands-on JupyterLab notebooks teach power system modelling with [PyPSA](https://pypsa.org) (Python for Power System Analysis). They start with basic Python and end with a year-long hydro cascade model.

> **Two ways to work:**
> - **Online, nothing to install:** click an *Open in Colab* badge below (or the 🚀 rocket button on any notebook page of the [course website](https://energylab-asia.github.io/edc_training_nov_2026/)).
> - **On your own computer:** download the course pack from **[05: Downloads](05_downloads.md)**, then follow [Setting up](#setting-up).

---

## Course contents

| # | Material | Open | What you will learn |
|---|----------|------|---------------------|
| 0 | [00_preparation.ipynb](00_preparation.ipynb) | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/EnergyLab-Asia/edc_training_nov_2026/blob/main/00_preparation.ipynb) | Python basics: variables, collections, maths, loops, functions and curve fitting, using a coal plant heat-rate example. |
| 1 | [01_getting_started_with_pypsa.ipynb](01_getting_started_with_pypsa.ipynb) | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/EnergyLab-Asia/edc_training_nov_2026/blob/main/01_getting_started_with_pypsa.ipynb) | How a PyPSA network is organised: components, static and time-varying data, plotting, solving, and exporting to Excel. |
| 2 | [02_build_a_pypsa_model.ipynb](02_build_a_pypsa_model.ipynb) | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/EnergyLab-Asia/edc_training_nov_2026/blob/main/02_build_a_pypsa_model.ipynb) | Build a network in code: snapshots, carriers, buses, generators, loads and a battery, then solve the model step by step. |
| 3 | [03_using_the_excel_io.ipynb](03_using_the_excel_io.ipynb) | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/EnergyLab-Asia/edc_training_nov_2026/blob/main/03_using_the_excel_io.ipynb) | Build a model in the course Excel template, then load, solve and export it. |
| 4 | [04_hydro_model.ipynb](04_hydro_model.ipynb) | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/EnergyLab-Asia/edc_training_nov_2026/blob/main/04_hydro_model.ipynb) | A cascade of hydro plants with reservoirs, inflows and rule curves, modelled hour by hour for a year. |
| 5 | [05_downloads.md](05_downloads.md) | | Download links for the course pack and each data file. |

## Setting up

You need Python 3.11 or newer and the packages listed in [`requirements.txt`](requirements.txt). Use **either** option below.

### Option A: Conda (recommended)

1. Install [Miniforge](https://github.com/conda-forge/miniforge) or [Anaconda](https://www.anaconda.com/download).
2. Open a terminal (on Windows, use *Miniforge Prompt* or *Anaconda Prompt*) in the course folder and run:

   ```bash
   conda env create -f environment.yml
   conda activate edc-pypsa
   jupyter lab
   ```

### Option B: pip

```bash
python -m venv .venv
# Windows:  .venv\Scripts\activate
# macOS/Linux:  source .venv/bin/activate
pip install -r requirements.txt
jupyter lab
```

JupyterLab opens in your browser. Open the notebooks in order, starting with `00_preparation.ipynb`, and run the **Set up** cell at the top of each one first. Each notebook is an empty workspace for you to write code in as you follow the presenter.

### Solver

The notebooks use the free [HiGHS](https://highs.dev) solver (`solver_name='highs'`), which is installed with the packages above. If you hold a Gurobi licence, you can use `solver_name='gurobi'` instead.

## Folder layout

```
edc_training_nov_2026/
├── 00_preparation.ipynb … 04_hydro_model.ipynb   workspace notebooks (one per exercise)
├── solutions/                                    full worked notebooks for the presenter
├── 05_downloads.md                               download links
├── data/                                         input files used by the notebooks
│   ├── blank_network.xlsx                        PyPSA Excel template (exercise 3)
│   ├── exercise_3_excel_io_data.xlsx             data for exercise 3
│   └── exercise_4_hydro_cascade_data.xlsx        data for exercise 4
├── outputs/                                      created when you run a notebook (not in Git)
├── logos/
├── environment.yml / requirements.txt            software to install
├── _config.yml, _toc.yml                         course website (Jupyter Book) settings
└── .github/workflows/                            builds the website and the course pack
```

Keep the notebooks and the `data/` folder together. The notebooks read files from `data/` and write results to `outputs/`.

## Getting help

- PyPSA documentation: <https://docs.pypsa.org>
- PyPSA examples: <https://docs.pypsa.org/latest/examples/>

---

<sub>Developed by Innovate for Impact for UK International Development and EnergyLab.</sub>
