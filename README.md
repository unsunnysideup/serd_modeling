# Speech Emotion Recognition Modeling

## Overview
This project explores the use of multiclass support vector machines (SVM) in speech emotion recognition, a topic widely explored in research nowadays and applied across a variety of fields such as education, healthcare, and customer service. Models are trained using data provided by a speech-only Kaggle subset of the Ryerson Audio-Visual Database of Emotional Speech and Song (RAVDESS), which comprises of 1,440 audio files from 24 professional actors. Two final models were built and evaluated, as explained in detail below:

### Emotion SVM Classifier by Speech
This SVM model was trained on extracted features quantifying the audio characteristics of random speech clips across a 5-fold cross-validation procedure. Hyperparameters wre finetuned using an exhaustive search algorithm (GridSearch). The resulting model achieved an overall accuracy of 75% and a nonweighted f1-score of 73%. 

### Speaker-Independent Emotion SVM Classifier by Speech
Previous model's biggest limitation was that it was trained across all speakers of the dataset, so it was not speaker-dependent. Expanding on this limitation, the project built this model through an experimentation exploring different combinations of features from literature review. Final model included the mean and standard deviations of 13 MFCCs and 8 spectral features, approximate entropy, spectral entropy, and the mean, standard deviation, and range of pitch contour. It achieved an average accuracy of 48% and f1-score of 46%. 

**For full detailed results and documentation,** [**please see the report here**](https://nbviewer.org/github/unsunnysideup/serd_modeling/blob/main/report.ipynb). The report is also viewable on github as [report.ipynb](https://github.com/unsunnysideup/serd_modeling/blob/main/report.ipynb)

**For initial data analysis exploring what the speech-only RAVDESS contains,** [**please see the exploratory data analysis here**](https://github.com/unsunnysideup/serd_modeling/blob/main/initial_data_analysis.ipynb)



