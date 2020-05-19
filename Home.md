Welcome to the DeepLearning wiki!

**Models and Methods**

We obtained the dataset of ECG signals along with the labels from the datasets provided in the Machine Learning class of 2017 (Kaggle, ML-2017 [12]). The signal is sampled at 150Hz. The dataset consists of 6822 ECG signals out of which 4040 signals are obtained from healthy individuals and 2192 ECG signals are taken from the individuals with a heart condition (Atrial flutter or Atrial fibrilation). The rest of the signals (590) correspond to ventricular diseases which we ignore in this work. In this way, the dataset includes 4040 healthy signals (label 0) and 2192 signals with heart condition (label 1). We divided our dataset in 3 parts, the 80% of the signals were used for the training, and 20% of the signals were used for testing. Note, that we perform this split before training. That is, the labels of the testing dataset were exclusively used for final test score, not for training. For the having a better accuracy of the training set, we performed cross-validation in this data partition [13]. From the training data, 90% was used for training and 10% was used for validation.


