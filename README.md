# AquaSense

CSAI 253, project P29. Does SMOTE help Logistic Regression identify potable samples?

Open [the executed notebook](202401032_P29_Code.ipynb) or [the 12-slide presentation](202401032_P29_Presentation.pdf). These are the two submission files.

## Run the experiment

1. Use Python 3.12 with Jupyter. The first notebook cell lists the tested package versions and install command.
2. Download [Water Quality and Potability](https://www.kaggle.com/datasets/uom190346a/water-quality-and-potability) and extract the CSV to Data/water_potability.csv beside the notebook.
3. Restart the kernel and run all cells in order.

The majority rule and plain Logistic Regression each missed all 256 potable test samples. SMOTE helped the model find 137, but introduced 185 false positives. Accuracy fell from 60.98% to 53.66%. This experiment cannot determine whether water is safe to drink.

[Relangi et al. (2026), Table 9](https://www.nature.com/articles/s41598-026-54560-7) provides the published comparison. This project uses a simplified protocol with one split seed.
