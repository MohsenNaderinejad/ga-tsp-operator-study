# Operator Choice in a Genetic Algorithm for the TSP

A modular genetic algorithm for a 35-city Traveling Salesperson Problem, used to measure how much each operator and parameter changes the tour it finds, checked against the exact optimum.

![Best tour found and a bad tour for contrast](figures/best_tour.png)

## Results at a glance

| | Tour length | Gap to optimum |
|---|---|---|
| Exact optimum (integer program) | 236.58 | 0 |
| Best tour found by the GA (one run) | 237.42 | 0.36% |
| Best combination, mean over 5 seeds (N = 100, G = 300) | 252.52 ± 9.59 | 6.7% |
| Same, with population N = 200 | 241.40 ± 6.68 | 2.0% |
| Worst combination, mean over 5 seeds | 382.91 ± 20.84 | 61.9% |

- **Operators matter a lot** (Kruskal-Wallis across 24 combinations, p ≈ 4 × 10⁻¹²). Order crossover (OX) and inversion mutation appear in all five best combinations.
- **The top three combinations tie** (p = 0.99 over five seeds), so “best combination” is a tie within seed noise, not a clear winner.
- **Replacement and selection interact.** Roulette wheel selection averaged 367.80 with generational replacement but 290.50 with steady-state replacement, because steady-state replacement supplies the selection pressure the roulette wheel lacks.
- **A larger population beats more generations at equal run time**, and a moderate mutation rate (0.3) beats both very low and very high ones. The crossover rate had no detectable effect.

The full argument, tables and figures are in the [report](report/report.pdf).

## What the project does

1. **Operator comparison.** 3 selections (tournament, roulette wheel, rank-based) × 2 crossovers (OX, CX) × 2 mutations (inversion, insert) × 2 replacements (generational with elitism, steady-state) = 24 combinations, each run with the same five seeds.
2. **Statistical check.** Kruskal-Wallis tests on whether the differences between combinations, and between parameter values, exceed seed noise.
3. **Parameter study.** Population size, generations, crossover rate and mutation rate, changed one at a time, with run time and convergence speed recorded.
4. **Exact reference.** The same instance solved exactly as an integer program (Dantzig-Fulkerson-Johnson formulation with subtour cuts added as needed, HiGHS solver), so every GA result is reported as a gap to the optimum.

## Data

`data/TSP-test.tsp` holds 35 cities taken from the TSPLIB instance gr229 (Groetschel). In TSPLIB the coordinates are geographic; in this project they are reduced to planar (x, y) points with Euclidean distances. Tour lengths are therefore in coordinate units and are not comparable with the official TSPLIB optimum for gr229.

## How to run

```bash
git clone https://github.com/MohsenNaderinejad/ga-tsp-operator-study.git
cd ga-tsp-operator-study
pip install -r requirements.txt
cd notebooks
jupyter notebook ga_tsp.ipynb
```

Run all cells. The whole notebook takes about two minutes and writes the figures to `figures/`. With the fixed seeds (91701, 1, 782, 81, 9425), every tour length in the report is reproduced exactly; run times depend on the machine.

## Repository layout

```
ga-tsp-operator-study/
├── README.md
├── LICENSE
├── requirements.txt
├── data/
│   └── TSP-test.tsp          35-city instance (subset of TSPLIB gr229)
├── notebooks/
│   └── ga_tsp.ipynb          GA, experiments, tests, exact optimum, figures
├── figures/                  figures written by the notebook
│   ├── convergence_top.png
│   ├── parameter_convergence.png
│   ├── parameter_bars.png
│   └── best_tour.png
└── report/
    ├── report.pdf            full project report
    └── report.tex            LaTeX source
```

## Origin and credits

This project started as Assignment 1 of the Bio-Inspired Computing course at the University of Tehran (Fall 2026). The statistical tests and the exact reference optimum were added afterwards. The city data come from TSPLIB (G. Reinelt, “TSPLIB: A traveling salesman problem library,” *ORSA Journal on Computing*, 1991).

## AI use

The algorithm design, the choice of operators and the experiment design are mine. ChatGPT (GPT 6.1) and Claude (Opus 5.5) helped write and debug parts of the GA code and the plotting code, wrote the crossing analysis of the tour map, and pointed out errors in my analysis, which I checked and corrected. For this version, Claude turned my original Persian report into the English report and wrote the code for the exact optimum and the statistical tests. I reviewed all code and text.

## License

[MIT](LICENSE)
