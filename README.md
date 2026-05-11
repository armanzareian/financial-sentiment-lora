# Financial Sentiment LoRA Final Project

Parameter-efficient fine-tuning of DistilBERT with LoRA for financial sentiment classification.

This repository contains the final CIS 732 project deliverables for Solo Team 7.

## Final Deliverables

- [Final report PDF](final_report/Team7_LoRA_DistilBERT_Final_Report.pdf)
- [Presentation PDF](final_project_presentation.pdf)
- [Main project notebook](financial_sentiment_lora.ipynb)
- [Statistical significance results](statistical_significance.csv)

## Figures

- [Confusion matrices](confusion_matrices.png)
- [Parameter efficiency](parameter_efficiency.png)
- [Training curves](training_curves.png)
- [Data efficiency](data_efficiency.png)

The report also keeps a copy of the figures in [final_report/figures](final_report/figures/) so the LaTeX report source can be recompiled.

## Project Summary

The project compares three models on the Financial PhraseBank `sentences_allagree` dataset:

1. TF-IDF features with class-balanced logistic regression.
2. Frozen DistilBERT with only the classifier head trained.
3. LoRA-adapted DistilBERT with adapters on the attention query and value projections.

The primary metric is held-out test macro F1. The LoRA DistilBERT model achieved 0.9325 macro F1 and 0.9471 accuracy while training 740,355 of 67,696,134 parameters, or 1.09% of the model.

## Reproducibility

Install the Python dependencies:

```bash
pip install -r requirements.txt
```

Run the notebook from top to bottom:

```bash
jupyter notebook financial_sentiment_lora.ipynb
```

The notebook loads the dataset from Hugging Face, trains/evaluates the models, regenerates the figures, and writes `statistical_significance.csv`. The statistical section expects the prediction arrays from the model sections to exist in memory, so run the full notebook before running that section alone.

## Report Source

- [LaTeX source](final_report/report.tex)
- [Bibliography](final_report/references.bib)

The compiled report is 6 pages in IEEE-style double-column format and includes the statistical evaluation required by the course rubric.
