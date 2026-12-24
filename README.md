Molecular biology engineer working on gene expression data: bulk RNA-seq, single-cell RNA-seq and patient cohorts.

### Projects

| Project | Question | Result |
|---|---|---|
| [Glucocorticoid response in airway cells](https://github.com/yacinetouil11-bioinfo/airway-glucocorticoid-rnaseq) | Which genes respond to steroids in every study? | 167 genes agree across three public studies |
| [Interferon response of immune cells](https://github.com/yacinetouil11-bioinfo/interferon-pbmc-scrnaseq) | Which responses are shared by all cell types? | 87 genes respond in all seven cell types; testing cells instead of patients gives false positives |
| [Anti-TNF response in ulcerative colitis](https://github.com/yacinetouil11-bioinfo/uc-antitnf-prediction) | Can a biopsy predict who will heal? | Only weakly: AUC 0.88 and 0.95 in the training cohorts, 0.67 and 0.68 in new patients |
| [RNA-seq pipeline](https://github.com/yacinetouil11-bioinfo/nf-rnaseq-counts) | Do raw reads give the published gene counts? | Correlation 0.99 for genes that do not share reads, with every sample matched to its own replicate |

Each project uses public data and has automatic tests. The three analyses come with a short PDF report and one command that repeats them.

### Tools

R (DESeq2, edgeR, limma, fgsea), Python (scanpy, PyDESeq2, scikit-learn), Nextflow, Salmon, Docker, Quarto, Git

Open to freelance RNA-seq and single-cell analysis.
