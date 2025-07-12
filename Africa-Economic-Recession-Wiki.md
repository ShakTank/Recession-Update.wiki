
**Economic Recession Using Machine Learning**


*🌐 Context and Motivation*

Economic recessions carry severe consequences—rising unemployment, reduced household incomes, higher inequality, and significant government budget deficits. Predicting recessions in advance can help policymakers, businesses, and financial institutions prepare mitigation strategies. Historically, however, very few economic downturns have been predicted months before they occurred, often due to limitations in traditional statistical methods, which assume linearity and struggle with dynamic, high-dimensional economic data.

The global shock of the Covid-19 pandemic underlined this challenge: economic indicators changed unpredictably, creating a pressing need for more robust and adaptive prediction models.



*🔍 Problem Addressed*

The study focused on improving recession prediction by tackling two core challenges:

Imbalanced data: Economic datasets typically contain many more “no recession” periods than “recession” periods, which can bias machine learning (ML) models.

Feature relevance: Including irrelevant or redundant economic indicators can degrade model accuracy and interpretability.



*⚙️ Methodological Approach*


_The study applied a machine learning pipeline that combined:_

Data preprocessing and feature engineering: Cleaning data, managing outliers, and transforming raw indicators into features suitable for ML.


_Handling class imbalance: Using techniques like:_

SMOTE (Synthetic Minority Oversampling Technique): Generates synthetic minority class examples by interpolating between existing ones.

ADASYN (Adaptive Synthetic Sampling): Focuses more on minority class samples that are harder to learn.


_Feature selection:_

Filter methods: Use statistical measures (e.g., correlation) independent of the model to select features.

Wrapper methods: Evaluate subsets of features by their effect on a classifier’s performance.


_Machine Learning Models:_

Random Forest (RF): An ensemble of decision trees that aggregates predictions to improve stability and accuracy.

Artificial Neural Network (ANN): Capable of modeling complex, non-linear relationships between features and outcomes.


_Model evaluation:_ Multiple metrics were applied to fairly assess performance, including: Precision, Recall, F1 Score: Focused on classification accuracy.
_ROC curves and AUC:_ Evaluating trade-offs between true positives and false positives.

_Additional measures:_ Cohen’s Kappa, Matthews Correlation Coefficient, RMSE, etc.



*📊 Key Findings*
Random Forest outperformed ANN in predicting recession events on the dataset.

Applying SMOTE and ADASYN improved the model’s ability to identify recession periods by reducing bias toward the majority class.

Combining filter and wrapper feature selection reduced feature space dimensionality and improved model interpretability and accuracy.

The study showed that machine learning models could effectively complement or outperform traditional statistical models in recession prediction.



*📌 Conclusion*
The dissertation effectively showed that machine learning models—when combined with careful data balancing and feature selection—offer a promising alternative to traditional econometric models for predicting economic recessions. This work lays the groundwork for broader adoption of ML in economic policy analysis, financial forecasting, and crisis preparedness.