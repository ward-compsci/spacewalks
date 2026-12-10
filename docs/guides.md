## Changing the output filename

For a chosen output filename define the optional arguments for the main call of `eva_data_analysis.py` (remembering to wrap in quotation marks if using spaces):
```python
python -m src.eva_data_analysis "input file" "output file"
```

The input file is assumed to be the default provided data file `data/eva-data.json`.
For the output filename `eva-results.csv` using the default `results/` subdirectory, you would then set the arguments as:

```python
python -m src.eva_data_analysis data/eva-data.json results/eva_results.csv
```

If you want to use a new subdirectory e.g. `clean/` just prepend the chosen filename with the subdirectory name e.g. `clean/eva-data.json`. Use only the filename if you wish to save to the project root directory (although this is not recommended). The scripts for both examples are below:

```python
python -m src.eva_data_analysis data/eva-data.json clean/eva_results.csv

python -m src.eva_data_analysis data/eva-data.json eva_results.csv
```
