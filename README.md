# Inventory Management

Notebook experiments for inventory prediction using e-commerce data and tree-based regression.

**Status:** ML experiment.

## Problem and approach

Tree-based regressors capture nonlinear patterns and provide a comparison against simpler inventory estimation methods.

## Architecture / workflow

```text
E-commerce data → cleaning → decision tree / random forest regression → prediction
```

## Advantages and trade-offs

Tree-based regressors capture nonlinear patterns and provide a comparison against simpler inventory estimation methods.

Historical filenames report model scores of 90 and 93.4 percent; the metric definition and results have not been independently verified. No operational inventory integration is established.

## Repository structure

`Exploration_&_Cleaning_Raw_Data.ipynb` — preparation; decision tree and random forest model notebooks — experiments; `data/` — supporting data.

## Installation and usage

Open the cleaning notebook first, followed by the model notebooks. Review feature availability and train/test separation.

## Testing and benchmarks

Historical filenames report model scores of 90 and 93.4 percent; the metric definition and results have not been independently verified. No operational inventory integration is established.

## License

No explicit license file was identified in the repository root.
