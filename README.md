# Machine Learning Practicals

A collection of university Python exercises covering data visualisation, image feature extraction, classification metrics, feature ranking, dimensionality reduction, linear discriminants, Bayes classification, k-nearest neighbours and support vector machines. The notebooks preserve the original academic implementations, with targeted reliability fixes and concise English documentation.

## Exercises

| Practical | Topic | Notebook | Scope |
| --- | --- | --- | --- |
| PL1 | Iris visualisation | [exiris.ipynb](01-iris-visualization/exiris.ipynb) | CSV loading and 2D/3D scatter plots; Iris section only |
| PL2 | Fruit feature extraction | [fruits.ipynb](02-fruit-feature-extraction/fruits.ipynb) | Segmentation, colour, circularity, candidate reflections and texture |
| PL3 | Classification metrics | [evaluationmetrics.ipynb](03-classification-metrics/evaluationmetrics.ipynb) | Binary and multiclass confusion matrices and explicit metric calculations |
| PL4 | Kruskal-Wallis and ROC | [kruskalwallis_roc.ipynb](04-kruskal-wallis-and-roc/kruskalwallis_roc.ipynb) | Violin plots, explicit Kruskal-Wallis ranking, correlation matrix and ROC/AUC ranking |
| PL5 | PCA and LDA | [pca_lda.ipynb](05-pca-and-lda/pca_lda.ipynb) | Explicit PCA and LDA on two 2-D datasets; scikit-learn PCA with Kaiser and Scree tests |
| PL6 | Linear discriminants | [week5.ipynb](06-linear-discriminants/week5.ipynb) | Euclidean, Mahalanobis and Fisher discriminants |
| PL7 | Bayes classifier | [bayes_classifier.ipynb](07-bayes-classifier/bayes_classifier.ipynb) | Gaussian Bayes classifiers for two and three classes, quadratic boundary and training error |
| PL8 | k-nearest neighbours | [knn.ipynb](08-knn/knn.ipynb) | kNN from scratch, comparison with scikit-learn and choice of k over repeated splits |
| PL9 | Support vector machines | [svm.ipynb](09-svm/svm.ipynb) | Hard-margin linear SVM with simplified SMO, margin, support vectors and comparison with scikit-learn |

Numbers follow the original practical labels. Folder READMEs describe each exercise's inputs and limitations.

## Setup

Validated with Python 3.12.14. Create an environment from the repository root:

```bash
python -m venv .venv
```

Activate it on Windows:

```powershell
.venv\Scripts\activate
```

Or on macOS/Linux:

```bash
source .venv/bin/activate
```

Install the shared scientific libraries and the notebook interface:

```bash
python -m pip install -r requirements.txt
python -m pip install notebook
python -m notebook
```

Open a notebook inside its exercise folder, select the environment's Python kernel, and run all cells in order. Its kernel working directory must be the exercise folder. The notebooks use paths relative to that folder. Jupyter Notebook normally starts each notebook kernel in the folder containing the notebook.

`requirements.txt` records the library versions used for validation; the notebook interface is installed separately. No package installation is performed inside the notebooks.

## Data and publication

The review package includes the originally supplied Iris CSV, 73 fruit JPEGs, two PL5 MATLAB datasets and cork-stopper workbook (one copy in each of PL4, PL5, PL6, PL7 and PL8). Their bytes and names are preserved. Dataset redistribution terms and original course-material licences were not supplied; inclusion in this review package does not establish permission for public redistribution. Confirm permission before uploading those inputs to a public repository. If permission is unavailable, keep the inputs private and document an authorised acquisition route. Notebooks may also contain data-derived plots and values; review those before public publication.

The assignment PDFs and unused image exports are not included. No licence for third-party data or course materials is asserted.

## Results and limits

PL2 is exploratory feature analysis, not a trained fruit classifier. PL3 evaluates fixed classification rules. PL4 ranks single features on the full data set without training a classifier. PL5 compares projections on the data used to compute them. In PL6, Euclidean and Mahalanobis results use fitting data, while Fisher has a held-out test split. PL7 reports training errors only. PL8 uses hold-out test errors, but the same splits are used to choose k. PL9 fits a small separable example without estimating a test error. These exercises demonstrate course concepts rather than production systems.

Original saved outputs and execution counts are retained for PL1, PL2, PL3 and PL6. They may contain historical installation logs, warnings, labels or example values that differ from the corrected source. Execution was validated separately. Run all cells and save locally to refresh outputs before publishing.

## Origin

Prepared from university machine learning practical work. Documentation and minor portability, compatibility and duplicated-code fixes were applied without replacing the original algorithms or adding new models.
