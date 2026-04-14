# Asset Depreciation Calculator (ЛР2)

A Python script that computes and visualizes asset depreciation using two methods:
1. **Linear method** - equal annual depreciation
2. **Reducing balance method** - accelerated depreciation

## Project Structure

- `main.py` - Main script with all calculation and visualization logic
- `file1` - Original source file (imported from GitHub)
- `chart1.png` - `chart12.png` - Generated chart outputs

## Tech Stack

- **Language:** Python 3.11
- **Libraries:** sympy, pandas, numpy, matplotlib

## Running the Script

The workflow runs `python3 main.py` which:
1. Calculates depreciation for a 5-year example (initial task)
2. Calculates depreciation for a 16-year individual task
3. Outputs tabular data to the console
4. Saves 12 chart images (chart1.png through chart12.png)

## Notes

- `matplotlib` is set to use the `Agg` backend (non-interactive, suitable for headless environments)
- Charts are saved as PNG files in the project root
