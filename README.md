# RDD2022 road damage detection in low light (YOLOv11n-CDL + adaptive gamma)

Reproduction of YOLOv11n-CDL (ConvSmart + DSA + P2 head) on RDD2022, extended to study
robustness to low light: low-light training augmentation, an AGE-style learned gamma
correction, and a brightness-gated version of it.

Notebook: [`notebooks/rdd2022_yolov11n_cdl_adaptive_age.ipynb`](notebooks/rdd2022_yolov11n_cdl_adaptive_age.ipynb)
(runs on Google Colab with a T4 GPU and saves artifacts to Google Drive).

## Model ladder

| Row | Model |
|---|---|
| R1 | Stock YOLOv11n |
| R2 | CDL (ConvSmart + DSA + P2 head) |
| R3 | CDL + low-light training augmentation |
| R4 | R3 + naive AGE (image-space gamma in [0.5, 1.5]) |
| R5 | R3 + brightness-gated AGE (final model) |

## Data

About 4,000 RDD2022 images (3,200 train / 400 val / 400 test), country-stratified,
split per country into contiguous blocks of sorted filenames. Classes: D00, D10, D20, D40.
Dark test sets (`dark_mild`, `dark_severe`) are generated once from the test split with a
physically motivated darkening + shot/read noise pipeline.

## Results (mAP@0.5, test, single seed, trained from scratch for 60 epochs)

| Model | clean | dark_mild | dark_severe |
|---|---|---|---|
| R1 baseline | 27.4 | 11.2 | 0.8 |
| R2 CDL | 30.1 | 10.9 | 1.3 |
| R3 CDL + aug | 29.4 | 14.4 | 2.8 |
| R4 + naive AGE | 27.5 | 14.5 | 2.8 |
| R5 + gated AGE | 30.2 | 15.6 | 3.3 |

See the Limitations section at the end of the notebook (single seed, small test set,
synthetic darkness, R5's gate designed after seeing R4's results).

## Contributors

- [Saran](https://github.com/saran-2004)
- [Rinu](https://github.com/rinuannvarghese05-bit)
- [clearlynew](https://github.com/clearlynew)
