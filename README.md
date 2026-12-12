# Movie recommendations with incomplete interaction graphs

Which 20 movies is a returning viewer likely to rate at least four stars? This project compares popularity, BPR matrix factorization, LightGCN and two graph perturbation training objectives on MovieLens. It then tests how rankings change when some of the interaction links disappear at scoring time.

LightGCN achieved the highest clean NDCG@20 (0.2037). With half the scoring links removed, it scored 0.1946, compared with 0.1941 for the model trained on the harder of two sampled graph views. The paired user-bootstrap interval for that difference includes zero.

## Read or run the experiment

Open the [executed notebook](workbook.ipynb) on GitHub, or download [the HTML workbook](workbook.html) and open it in a browser to read the saved figures, code and results. The [slides](presentation/slides.pptx) and [English script with Chinese presenter cues](presentation/speaker-script.docx) follow the same experiment.

To rerun, start Jupyter in the repository root and execute the notebook from top to bottom. The recorded run used Python 3.9.18 and PyTorch 2.0.1 on CPU. The notebook also imports NumPy, pandas, SciPy, Matplotlib and IPython. Both input CSV files are included in `ml-latest-small/`.

## Data

The MovieLens small dataset was collected by GroupLens. The included files retain the [dataset's terms and citation information](ml-latest-small/README.txt). See also [Harper and Konstan, *The MovieLens Datasets: History and Context*](https://doi.org/10.1145/2827872).
