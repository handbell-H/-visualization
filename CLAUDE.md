# CLAUDE.md

## Project Overview

A collection of standalone Python visualization scripts for Korean geographic and demographic data. Each numbered directory contains an independent visualization project producing publication-quality PNG or interactive HTML outputs. The project is authored by a researcher at KRIHS (Korea Research Institute for Human Settlements).

**Contact:** handbell@krihs.re.kr

## Repository Structure

```
-visualization/
├── 1. Grid_Viz/                          # Grid heatmap of 229 municipalities
├── 2. Grid_Broken_line_graph/            # Population trend line graphs on map grid
├── 3. Violin plot by city/               # Infrastructure satisfaction violin plots
├── 4. Violin plot by city_2 year comparison/  # Split violin (2019 vs 2023)
├── 5. Ratio plot by 21th presidential election results/  # Election stacked bars on map
├── 6. 3D spring plot - Monthly population by city/       # Interactive 3D spiral (Plotly)
├── 7. ridgeplot by seoul apt price/      # Seoul apartment price ridge plots
├── 8. ridgeplot by seoul apt price_2 year comparison/    # Ridge plots (2024 vs 2025)
├── 9. dumbbel plot by 2 ratios/          # Infrastructure vs elderly population dumbbell
├── README.md                             # Project documentation (Korean)
└── .gitignore                            # Standard Python gitignore
```

Each directory contains:
- One or more `.py` scripts (the visualization code)
- One or more `.csv` data files (input data, Korean-encoded)
- Output files: `.png` (static) or `.html` (interactive Plotly)

## Technology Stack

- **Language:** Python 3
- **Core libraries:** pandas, numpy, matplotlib, seaborn, plotly
- **Font handling:** matplotlib.font_manager (Korean font support)
- **No package manager config** — no `requirements.txt`, `pyproject.toml`, or `setup.py`

### Required Python packages

```
pandas
numpy
matplotlib
seaborn
plotly
```

## How to Run

Each script is standalone. Run directly with Python:

```bash
python "1. Grid_Viz/grid_visualization_sgg_229.py"
```

**Note:** Many scripts contain hardcoded Windows paths (e.g., `Z:/`, `W:/`, `c:/Windows/Fonts/`) for data loading and font configuration. These paths will need modification when running on non-Windows systems or different directory structures.

## Key Patterns and Conventions

### Script structure
Every script follows the same pipeline:
1. Import libraries and configure Korean fonts
2. Load CSV data (often EUC-KR or CP949 encoded)
3. Preprocess/aggregate data with pandas
4. Build visualization with matplotlib/seaborn/plotly
5. Save output (PNG at 300 DPI or HTML)

### Korean font handling
Scripts detect the OS and set fonts accordingly:
- **macOS:** `AppleGothic`
- **Windows:** `c:/Windows/Fonts/malgun.ttf` (Malgun Gothic)
- **Linux:** Not configured by default — install a Korean font and update the script

### Data encoding
CSV files use Korean-specific encodings:
- `encoding='euc-kr'` or `encoding='cp949'` for older government data
- UTF-8 for newer files

### Geographic grid system
Several scripts use a custom cartogram grid (`BORDER_LINES`) mapping 229 Korean municipalities to X/Y coordinates on a simplified map layout. Grid coordinate data is stored in accompanying CSV files.

### Output conventions
- Static plots: `plt.savefig(path, dpi=300, bbox_inches='tight')`
- Interactive plots: `fig.write_html(path)` (Plotly)

## Code Style

- Comments and variable names are in **Korean**
- No docstrings or type hints
- No formal linter or formatter configuration
- Mixed single/double quotes
- Functional style (no classes, scripts run top-to-bottom or use simple functions)

## Testing

No test framework or test files exist. This is a research visualization project — scripts are validated by visual inspection of outputs.

## CI/CD

No CI/CD pipelines or GitHub Actions are configured.

## Important Notes for AI Assistants

- **Language:** README and code comments are in Korean. Preserve Korean text when editing.
- **Directory names contain spaces and special characters.** Always quote paths in shell commands.
- **Hardcoded paths:** Data loading paths reference Windows drives. Adapt when running elsewhere.
- **No dependency management:** Install packages manually with `pip install pandas numpy matplotlib seaborn plotly`.
- **Each directory is independent.** Changes in one visualization project do not affect others.
- **Data files are committed to the repo.** CSV files in each directory are the actual datasets used.
- **Output files are also committed.** PNG/HTML outputs are checked in for reference.
