# Decision Trees and Random Forest - Practice/Revision

## Overview  
This project revisits the **Decision Tree** and **Random Forest** models on the **Heart Disease Dataset** to classify patients as having heart disease or not.  
It includes model visualization, overfitting control, feature importance analysis, and cross-validation.

---

## Steps Practiced  

1. **Decision Tree Classifier**  
   - Trained a decision tree using all features.  
   - Visualized the structure with `plot_tree()`.  

2. **Overfitting Control**  
   - Used `max_depth` to simplify the tree and avoid overfitting.  

3. **Random Forest Classifier**  
   - Trained with 100 estimators.  
   - Compared results with the decision tree.  

4. **Feature Importances**  
   - Extracted and sorted importance scores from the random forest.  

5. **Cross-Validation**  
   - Used 5-fold cross-validation to evaluate performance reliability.  

---

## Results  

| Model                       | Accuracy |
|-----------------------------|----------|
| Decision Tree (no limit)    | ~98.54%  |
| Decision Tree (max_depth=4) | ~80.00%  |
| Random Forest               | ~98.54%  |
| Mean CV Accuracy (RF)       | ~99.71%  |

---

## How to Run  

1. Clone this repository
2. Install required packages (scikit-learn, matplotlib, etc.)
3. Open the notebook in Jupyter or Colab
4. Run all cells
