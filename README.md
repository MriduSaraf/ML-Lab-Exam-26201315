Machine Learning Laboratory Examination

Roll Number: 26201315  
Course: M.Tech Artificial Intelligence  
Institute: NIT Jalandhar

 Practical Questions

Q1 – Housing Price Prediction
Implemented Ordinary Least Squares Linear Regression using bedrooms and bathrooms to predict house prices. Compared model performance with a training-mean baseline using MAE, RMSE and R².

Q2 – Iris Classification
Applied StandardScaler and PCA to reduce four features to two principal components. Compared Linear SVM classification performance on original and PCA-transformed features.

Q3 – Mall Customer Segmentation
Implemented Lloyd's K-Means algorithm from scratch using NumPy. Evaluated K=3, 4 and 5 using inertia and silhouette score and benchmarked against sklearn KMeans using identical initial centroids.

Files
- easy.ipynb – Housing Regression
- moderate.ipynb – Iris PCA and SVM
- hard.ipynb – NumPy K-Means

Requirements
Install dependencies using:

`pip install -r requirements.txt`

Dataset Sources
- Housing: https://www.kaggle.com/datasets/yasserh/housing-prices-dataset
- Iris: https://www.kaggle.com/datasets/uciml/iris
- Mall Customers: https://www.kaggle.com/datasets/vjchoudhary7/customer-segmentation-tutorial-in-python

Download the datasets from the provided sources and place the CSV files in the repository folder before running the notebooks.

Execution
Open each notebook in Jupyter or VS Code and execute all cells from top to bottom.

