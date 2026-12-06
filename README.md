# 🌸 Iris Flower Classification Using KNN

## 📌 Project Overview

This project is a Machine Learning-based Iris Flower Classification system that predicts the species of an Iris flower using the K-Nearest Neighbors (KNN) classification algorithm.

The application takes four flower measurements as input and predicts which Iris species the flower belongs to.

The project uses Python for Machine Learning and Flask to create a web application.

## 🎯 Project Objective

The main objective of this project is to build a Machine Learning model that can classify Iris flowers into three different species based on their physical measurements.

## 🛠️ Technologies Used

- Python
- Pandas
- NumPy
- Scikit-learn
- K-Nearest Neighbors (KNN)
- Flask
- HTML
- Pickle
- PyCharm

## 📊 Dataset Information

The Iris dataset contains four input features:

| Feature | Description |
|---|---|
| Sepal Length | Length of the sepal in cm |
| Sepal Width | Width of the sepal in cm |
| Petal Length | Length of the petal in cm |
| Petal Width | Width of the petal in cm |

### Target Classes

The model predicts one of the following three Iris species:

1. Iris Setosa
2. Iris Versicolor
3. Iris Virginica

## 🤖 Machine Learning Algorithm

**K-Nearest Neighbors (KNN)**

KNN is a supervised Machine Learning classification algorithm. It predicts the class of a new data point by finding the nearest data points and selecting the most common class among them.

The trained KNN model is saved as a Pickle file (`KNN_Model.pkl`) and loaded into the Flask application.

## ⚙️ Project Workflow

1. Load the Iris dataset.
2. Understand and prepare the dataset.
3. Train the KNN classification model.
4. Test the trained model.
5. Save the trained model using Pickle.
6. Create a Flask web application.
7. Load the saved model into Flask.
8. Accept four flower measurements from the user.
9. Predict the Iris flower species.
10. Display the prediction on the web page.

## 📁 Project Structure

```text
Iris-Flower-Classification/
│
├── app.py
├── KNN_Model.pkl
├── requirements.txt
├── Procfile
│
└── templates/
    └── index.html
```

## 🚀 How to Run the Project

### Step 1: Clone the Repository

```bash
git clone YOUR_GITHUB_REPOSITORY_LINK
```

### Step 2: Open the Project

Open the downloaded project folder in PyCharm.

### Step 3: Install Required Libraries

```bash
pip install -r requirements.txt
```

### Step 4: Run the Flask Application

```bash
python app.py
```

### Step 5: Open the Website

Open the following URL in your browser:

```text
http://127.0.0.1:5000/
```

Enter the four flower measurements and click the Predict button to get the predicted Iris species.

## 📦 Requirements

The project dependencies are listed in `requirements.txt`:

- Flask
- NumPy
- Pandas
- Scikit-learn
- Gunicorn

## 💾 Saved Model

The trained Machine Learning model is stored in:

`KNN_Model.pkl`

The Flask application loads this model using Python's Pickle library and uses it to make predictions.

## 🌐 Deployment

The application can be deployed using Render.

The `Procfile` is included to configure the application startup command for deployment.

## 🔮 Future Improvements

- Improve model performance.
- Add more visualization features.
- Improve the frontend design.
- Add prediction history.
- Make the application more user-friendly.

## 👨‍💻 Author

**Subrat Kumar**

## 📌 Conclusion

This project demonstrates how Machine Learning can be integrated with a Flask web application to create a practical Iris Flower Classification system.

It provides hands-on experience with data processing, KNN classification, model saving using Pickle, and web application development using Python and Flask.
