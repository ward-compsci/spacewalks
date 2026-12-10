## Changing the output filename

For a chosen output filename in the `results` subdirectory define the optional arguments for the main call of `eva_data_analysis.py` (remembering to wrap in quotation marks if using spaces):
```python
python -m src.eva_data_analysis "input file" "output file"
```

For the output filename `eva-results.csv` and provided data file:

```python
python -m src.eva_data_analysis data/eva-data.json results/eva_results.csv
```
