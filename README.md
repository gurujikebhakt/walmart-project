# Sales calculations

Migrated here after I lost access to my college email upon graduation and could no longer access the original project. The surviving snippets cover CSV input, sample grain sales and pandas. The CSV reader expects a local grain_sales.csv file.

## New Python exercise

Calculate revenue from pairs of quantities and unit prices. Save the example as `exercise.py` and run `python exercise.py` with Python 3.8 or later.

```python
def revenue(items):
    return sum(qty * price for qty, price in items)

assert revenue([]) == 0
print(revenue([(3, 20), (2, 15)]))
```

Expected output is `90`.
