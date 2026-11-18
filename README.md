# Network Intrusion Anomaly Detection

This project implements and compares three anomaly-detection approaches on the KDD Cup 1999 network intrusion dataset: two LSTM autoencoders and a K-Means baseline. The autoencoders are trained on sequences labeled as normal traffic and flag anomalies when reconstruction error exceeds a threshold.

## Project contents

| File | Description |
| --- | --- |
| `01_LSTM_AE.ipynb` | Basic LSTM autoencoder using numerical and binary features. |
| `02_LSTM_AE.ipynb` | Bidirectional LSTM autoencoder using one-hot encoded categorical features. |
| `03_KMeans_Baseline.ipynb` | K-Means baseline with one-hot encoding, standardization, and PCA. |
| `Assignment 2.pdf` | Submitted report describing the dataset, methods, results, and conclusions. |

The dataset is not included. This follows the assignment submission instructions.

## Methods

### Basic LSTM autoencoder

The notebook removes the `protocol_type`, `service`, and `flag` categorical fields, scales the remaining features with `MinMaxScaler`, and creates sequences of 10 connections. It trains an encoder-decoder LSTM on sequences whose final record is labeled normal. The model uses a 64-unit LSTM encoder, `RepeatVector`, and a 64-unit LSTM decoder with a time-distributed dense output. Anomaly scores are mean squared reconstruction errors; the threshold is the 95th percentile of errors for normal sequences.

### Bidirectional LSTM autoencoder

This version one-hot encodes `protocol_type`, `service`, and `flag`, combines those features with the numerical and binary features, scales them, and forms sequences of 10 connections. A bidirectional LSTM encoder and LSTM decoder are trained on normal sequences. It uses the same reconstruction-error approach and 95th-percentile threshold.

### K-Means baseline

The baseline one-hot encodes categorical features, standardizes numerical and binary features, and reduces dimensionality to 48 principal components. A two-cluster K-Means model is fitted to the training partition. Validation labels are used to identify which cluster represents attacks, and the resulting predictions are evaluated on the test partition.

## Reported results

The figures below are transcribed from the included report. Attack-class metrics are shown for the two autoencoders; the report provides precision, recall, F1, and ROC-AUC for K-Means.

| Model | Accuracy | Attack precision | Attack recall | Attack F1 | ROC-AUC |
| --- | ---: | ---: | ---: | ---: | ---: |
| Basic LSTM autoencoder | 52% | 52% | 6% | 11% | — |
| Bidirectional LSTM autoencoder | 57% | 75% | 16% | 26% | — |
| K-Means baseline | — | 0.82 | 0.44 | 0.57 | 0.65 |

The bidirectional model improves attack recall and F1 over the basic autoencoder in the reported experiment. K-Means has the highest reported recall and F1 among these results, while its ROC-AUC is 0.65. These values are the submitted report's results and may vary when the notebooks are rerun.

## Setup

Use a Python environment compatible with TensorFlow and the installed scikit-learn version. The notebooks use `OneHotEncoder(sparse_output=False)`, available in scikit-learn 1.2 and later.

Install the required packages:

```bash
python -m pip install jupyter numpy pandas matplotlib scikit-learn tensorflow
```

## Dataset setup

Obtain the KDD Cup 1999 dataset files and place the training and test files at these paths:

```text
project-root/
├── data/
│   ├── Train.txt
│   └── Test.txt
├── 01_LSTM_AE.ipynb
├── 02_LSTM_AE.ipynb
└── 03_KMeans_Baseline.ipynb
```

The notebooks expect the files to have the standard KDD Cup 1999 connection-record format. The dataset is intentionally excluded from this repository.

## Run the notebooks

From the project root, start Jupyter:

```bash
jupyter notebook
```

Open a notebook and run its cells from top to bottom. Run each model notebook separately. Training runs may take time depending on the machine and TensorFlow configuration.

## Reproducibility and evaluation notes

The K-Means model uses `random_state=42`; the two LSTM notebooks do not set all random seeds, so results may vary between runs.

The submitted notebooks combine the provided training and test records before fitting feature scalers/encoders. The autoencoder notebooks also select normal training sequences from the combined data, and the K-Means notebook uses validation labels to map a cluster to the attack class. These choices allow information from held-out data or labels to influence parts of the experiment. Interpret the reported metrics as exploratory results rather than leakage-free estimates of performance on unseen data.
