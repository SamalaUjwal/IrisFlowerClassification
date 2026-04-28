## Iris Flower Classification (Machine Learning Project)

## Objective

The goal of this project is to classify iris flowers into three species:
* Setosa
* Versicolor
* Virginica

based on measurements of:
* Sepal length & width
* Petal length & width

## Dataset

* Source: Built-in dataset from Seaborn / scikit-learn
* Total samples: 150
* Features: 4 numerical features
* Target: Species (3 classes)


## Project Workflow

### Data Loading
* Dataset was loaded using Seaborn library.
### Exploratory Data Analysis (EDA)
* Distribution plots
* Pairplot visualization
* Correlation heatmap
* Class balance analysis

 **Sweetviz EDA Report:**
Link : file:///C:/Users/samal/Downloads/iris_report.html


### Data Preprocessing
* No missing values
* No scaling required (for basic models)
* Features separated into X and target y

### Train-Test Split
* 80% Training
* 20% Testing


### Model Used
* Logistic Regression


### Model Evaluation
* Accuracy Score
* Confusion Matrix
* Classification Report


## Results

| Metric            | Value |
| ----------------- | ----- |
| Training Accuracy | 0.975 |
| Testing Accuracy  | 1.000 |

* Model performs well with high accuracy and low misclassification.


## Confusion Matrix
<img width="625" height="490" alt="image" src="https://github.com/user-attachments/assets/4ae2f72e-2ff6-4613-88e4-fa1f56313d55" />


## Key Insights
* Setosa is easily separable from other classes
* Petal features are highly important
* Slight overlap between Versicolor & Virginica


## Technologies Used
* Python
* NumPy
* Pandas
* Matplotlib
* Seaborn
* Scikit-learn
* Sweetviz


## Project Structure

```
iris-classification/
│
├── IrisFlowerClassification.ipynb
├── iris_report.html
├── README.md
```

## Author

Samala Ujwal
