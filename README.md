# 🧪 Task 6: K-Nearest Neighbors (KNN) Classification

## 📌 Objective
Implement and understand **K-Nearest Neighbors (KNN)** for classification problems using Python’s Scikit-learn library, visualize decision boundaries, and explore how different `k` values affect performance.

---

## 🛠 Tools & Libraries Used
- **Python 3.x**
- **Pandas** – Data handling
- **NumPy** – Numerical operations
- **Scikit-learn** – KNN model, scaling, and evaluation
- **Matplotlib** – Plotting and visualizations

---

## 📁 Dataset
We use the **Iris dataset** (built-in from `sklearn.datasets`).

- **Features**: sepal length, sepal width, petal length, petal width  
- **Target**: Flower species (`Setosa`, `Versicolor`, `Virginica`)

---

## 📖 Steps to Run the Project

### 1️⃣ Load & Explore Dataset
- Use `load_iris()` from `sklearn`
- Check dataset shape, feature names, and target names

### 2️⃣ Data Preprocessing
- Select features (first 2 features for 2D visualization)
- Normalize features using `StandardScaler`

### 3️⃣ Train the Model
- Create a `KNeighborsClassifier` object
- Train the model with `.fit()`

### 4️⃣ Experiment with k values
- Try `k = 1, 3, 5, 7, 9`
- Compare accuracy and decision boundaries

### 5️⃣ Evaluate Model
- Calculate **Accuracy**
- Show **Confusion Matrix**

### 6️⃣ Visualize Decision Boundaries
- Create meshgrid for feature space
- Predict class for each grid point
- Plot with different colors for each class

---

## 📊 Example Accuracy Output
| k  | Accuracy |
|----|----------|
| 1  | 96.67%   |
| 3  | 95.00%   |
| 5  | 96.67%   |
| 7  | 95.56%   |

---

## 🎨 Decision Boundary Example
A plot showing:
- Regions classified into different flower types
- Actual sample points on top of the colored regions

---

