# Compartmental Modeling of Fare-Free Public Transit

> [!NOTE]
> Code and data for the senior thesis in mathematics of Liz Tsalaja, Bates College, 2026.
> Advisor: Professor Meredith Greer.

## About the project

Nearly 300 localities worldwide have adopted some form of fare-free public transit, and
removing fares consistently increases ridership. However, most evaluations of fare-free
policies rely on boardings, which count trips, not people. As such, an increase in
boardings does not tell us whether the policy brought new people into the system, or
whether people who were already riding simply started riding more often.

In this thesis, we ask how much of the increase in boardings after fare elimination comes
from new riders, and how much comes from existing riders riding more often. To study this,
we build compartmental models that divide people into potential riders ($P$), infrequent
riders ($E_L$), and frequent riders ($E_H$), and use ordinary differential equations to
describe how people move between these groups over time. We fit each model to monthly
boardings data by choosing the parameter values that minimize the residual sum of
squares (RSS).

We study two places that removed fares on their whole network:

- **Missoula, Montana (Mountain Line)**, which removed fares in January 2015.
- **Aubagne, France (Lignes de l'Agglo)**, which removed fares in May 2009.

We use three models:

| Model | Place | Idea |
|---|---|---|
| $E_LE_H$ | Missoula | No new riders: existing riders ride more or less often. |
| $PE_LE_H$ | Missoula | New riders can start riding, and riders can stop riding. |
| $PE_LE_H$ with interaction terms | Aubagne | New riders join through contact with riders, and some rates change when fares are removed. |

## Repository structure

```
math-thesis-pt/
├── data/
│   ├── Aubagne/
│   │   └── aubagne_boardings.csv          # Monthly boardings, January 2008 to December 2016
│   └── Missoula/
│       ├── Complete_Monthly_Ridership_(with_Adjustments_and_Estimates).csv   # Raw NTD file
│       ├── missoula_monthly_data.csv      # Cleaned monthly data, January 2011 to December 2019
│       └── missoula_PELEH_results.npy     # Saved grid search results for the PE_LE_H model
├── data-work/
│   ├── Aubagne/
│   │   └── aubagne_data.ipynb             # Calculations from the Aubagne data
│   └── Missoula/
│       ├── data_cleaning.ipynb            # Raw NTD file -> missoula_monthly_data.csv
│       └── calculations.ipynb             # Calculations from the Missoula data
├── models/
│   ├── Aubagne/                           # PE_LE_H model with interaction terms (Chapter 4)
│   └── Missoula/                          # E_LE_H and PE_LE_H models (Chapter 3)
├── figures/                               # Figures used in the thesis, saved by the notebooks
├── environment.yml                        # Conda environment
├── .gitignore
└── README.md
```

The notebooks in `data-work/` contain every number in the thesis that comes directly from
the data, such as mean boardings before and after fare elimination, seasonality, the
starting populations, and what boardings alone can tell us. The notebooks in `models/`
contain everything that depends on fitting a model. Each model notebook ends with a cell
that prints the numbers used in the thesis.

## Data sources

- **Missoula:** Federal Transit Administration, National Transit Database,
  *Complete Monthly Ridership (with Adjustments and Estimates)*. We use Mountain Line
  (NTD ID 80009), fixed-route bus, directly operated.
- **Aubagne:** Lignes de l'Agglo, *Rapport annuel 2016*, page 37, "La fréquentation
  mensuelle (hors bus à la demande)". The monthly table was typed in by hand.
  `aubagne_data.ipynb` checks it against the yearly totals printed in the report.

## Reproducing the results

1. Clone the repository:

   ```
   git clone https://github.com/jtsalaja/math-thesis-pt.git
   cd math-thesis-pt
   ```

2. Create and activate the conda environment:

   ```
   conda env create -f environment.yml
   conda activate fare-free-thesis
   ```

3. Run the notebooks, running all cells from the top:

   1. `data-work/Missoula/data_cleaning.ipynb` (only needed to recreate `missoula_monthly_data.csv` from the raw NTD file)
   2. `data-work/Missoula/calculations.ipynb`
   3. the Missoula models in `models/Missoula/`, starting with $E_LE_H$
   4. `data-work/Aubagne/aubagne_data.ipynb`
   5. the Aubagne model in `models/Aubagne/`


## Notes on the code

The code for the models follows the approach in Meredith Greer's textbook *Mathematical Epidemiology and More*:
each model is a Python function solved with `odeint` from SciPy.

The notebooks are meant to be read alongside the thesis.
