## Dataset

Source: Iris Dataset on Kaggle

## Features:

SepalLengthCm – Sepal length in cm

SepalWidthCm – Sepal width in cm

PetalLengthCm – Petal length in cm

PetalWidthCm – Petal width in cm

Species – Target class (Setosa / Versicolor / Virginica)

##Project Workflow

 ## Import Libraries
Used Python libraries: pandas, numpy, matplotlib, seaborn, scikit-learn.

Data Loading & Exploration
Loaded the dataset, checked missing values, and summarized data.

Exploratory Data Analysis (EDA)

Pairplots and correlation heatmaps to understand relationships.

Visualization of feature distributions.

Data Preprocessing

Dropped unnecessary columns.

Encoded the categorical target (LabelEncoder).

Split data into 80% training and 20% testing sets.

Model Building

Trained a RandomForestClassifier using Scikit-learn.

Model Evaluation

Measured performance using:

Accuracy

Confusion Matrix

Classification Report (Precision, Recall, F1-score)

Feature Importance

Visualized which features most influence classification.

Model Saving 

Saved trained model using joblib.dump() for reuse.
