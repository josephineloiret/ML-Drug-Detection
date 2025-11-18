# Drug Detection Project

This project leverages machine learning to predict drug prescriptions based on patient characteristics including age, sex, blood pressure, cholesterol levels, and sodium-to-potassium ratio. The project compares four different machine learning models (Naive Bayes, Decision Trees, Random Forest, and Neural Networks) with and without hyperparameter tuning to determine the most effective approach for drug classification. The implementation includes comprehensive data preprocessing, feature selection using ANOVA, hyperparameter optimization via grid search, and performance visualization comparing model accuracies.

## Instructions for Running

1. **Install Required Dependencies**: Ensure you have Python 3.x installed along with the following packages:
   ```bash
   pip install pandas numpy scikit-learn scikeras keras matplotlib
   ```

2. **Prepare the Dataset**: Make sure the `drug200.csv` file is in the same directory as the notebook.

3. **Run the Notebook**: Open `CSCI184_PROJECT.ipynb` in Jupyter Notebook or JupyterLab and execute all cells sequentially. Alternatively, you can run it programmatically using:
   ```bash
   jupyter nbconvert --to notebook --execute CSCI184_PROJECT.ipynb
   ```

4. **View Results**: The notebook will generate visualizations comparing model performances and hyperparameter tuning effects. All results will be displayed inline within the notebook.

## File Descriptions

- **CSCI184_PROJECT.ipynb**: The main Jupyter notebook containing the complete machine learning pipeline. It includes data preprocessing (encoding categorical variables, creating ranges for numerical features), feature selection using ANOVA F-test, hyperparameter tuning for all four models, model training and evaluation, and visualization of results comparing models and hyperparameter configurations.

- **drug200.csv**: The dataset file containing 200 patient records with features (Age, Sex, BP, Cholesterol, Na_to_K) and target drug classifications. This CSV file is loaded and processed by the notebook to train and test the machine learning models.

