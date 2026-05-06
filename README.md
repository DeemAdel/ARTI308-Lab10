# ARTI308-Lab10

# Support Vector Machines for Iris Classification

## Dataset

- Dataset: Iris (loaded from seaborn)
- Rows: 150
- Features: 4
- Target: species (setosa, versicolor, virginica)

## Data Preprocessing Steps

### 1. Data Exploration

- Checked dataset structure using basic inspection
- Observed feature distributions using pairplot
- Identified `species` as the target label

### 2. Missing Values

- No missing values in the dataset

### 3. Duplicate Removal

- No duplicate handling required

### 4. Data Consistency

- All feature values are numeric and within expected ranges


## Exploratory Data Analysis (EDA)

- Used pairplot to visualize relationships between features
- Used KDE plot to visualize distribution of setosa class
- Observed clear separation for some feature combinations


## Model Building

### 1. Feature Selection

- Input features: sepal_length, sepal_width, petal_length, petal_width
- Target variable: species

### 2. Train-Test Split

- Split dataset into training (70%) and testing (30%)


## Models Used

### 1. Support Vector Classifier (SVC)

- Trained SVM model using default parameters
- Applied model on training data

### 2. GridSearchCV Optimization

- Tuned hyperparameters `C` and `gamma`
- Tested multiple combinations to improve performance


## Model Evaluation

- Evaluated models using:

  - Confusion Matrix
  - Classification Report

- Compared default SVM with optimized model
- GridSearchCV improved classification performance


## Tools & Libraries

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
