# Predict Price of Airline Tickets

![Notebook](https://img.shields.io/badge/Notebook-Jupyter-orange)
![Python](https://img.shields.io/badge/Python-3.x-blue)

Short, beginner-friendly notebook that demonstrates data cleaning, feature engineering, visualization, and simple regression modelling to predict airline ticket prices from the included CSV dataset.

## Table of Contents
- [Features](#features)
- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [Installation](#installation)
- [Usage](#usage)
- [Configuration / Environment Variables](#configuration--environment-variables)
- [Requirements / Dependencies](#requirements--dependencies)
- [Running Tests](#running-tests)
- [Contributing](#contributing)
- [License](#license)
- [Acknowledgements](#acknowledgements)

## Features
- Data loading and basic validation (duplicate & missing value handling)
- Exploratory data analysis and visualizations (histogram, boxen, heatmap)
- Feature engineering (label encoding, duration parsing, route splitting)
- Scaling and modelling with linear models (Linear Regression, Ridge, Lasso) and hyperparameter search via `GridSearchCV`

## Tech Stack
- Python (Jupyter Notebook)
- pandas, numpy
- matplotlib, seaborn
- scikit-learn

## Project Structure
- [project.ipynb](project.ipynb) — main Jupyter notebook containing data processing, EDA and modelling code
- [Predict Price of Airline Tickets.csv](Predict%20Price%20of%20Airline%20Tickets.csv) — dataset used by the notebook

## Installation
1. Clone the repository:

```bash
git clone <repo-url>
cd <repo-folder>
```

2. Create and activate a virtual environment (recommended):

```bash
python3 -m venv .venv
source .venv/bin/activate
```

3. Install dependencies:

```bash
pip install -r requirements.txt
```

4. Launch Jupyter Notebook/Lab:

```bash
jupyter notebook project.ipynb
# or
jupyter lab
```

## Usage
- Open and run the cells in [project.ipynb](project.ipynb).
- The notebook walks through data loading, cleaning, visualization and a modelling pipeline.
- To reproduce the modelling results, run cells in order from top to bottom. If cells use cached variables, consider restarting the kernel and running all cells.

## Configuration / Environment Variables
- This project uses no external API keys or environment variables.
- Ensure the CSV dataset file remains in the repository root so the notebook can read it using the existing relative path.

## Requirements / Dependencies
- A minimal `requirements.txt` is provided. It contains the libraries used in the notebook.
- To reproduce, install them via `pip install -r requirements.txt`.

## Running Tests
- There are no automated tests included with this repository. For notebook projects, the recommended manual validation is:
  - Restart kernel and run all cells.
  - Inspect outputs and visualizations for errors.

## Contributing
- Contributions are welcome. Suggested process:
  1. Fork the repository.
  2. Create a feature branch: `git checkout -b feat/your-feature`.
  3. Make changes and add clear commits.
  4. Open a pull request describing your changes and rationale.
- Consider adding small automated checks (e.g., pre-commit hooks, unit tests) if you add scripts or modules.

## License
- No license file is present in the repository. Before publishing as open-source, add a `LICENSE` file.
- Recommended: MIT License — to apply it, add a `LICENSE` file with the MIT text and update this README.

## Acknowledgements
- Dataset: included as `Predict Price of Airline Tickets.csv` (source not specified in repository). If you used a public dataset source, please add attribution here.

---

If you'd like, I can:
- Pin exact dependency versions into `requirements.txt` by running an environment capture, or
- Add a sample `LICENSE` (MIT) and a short `CONTRIBUTING.md` template.