# Work done so far:

Target: Test Results

## Data Exploration:

1. Max and Min Billing Amount per Insurance Provider
2. Linear Correlation
3. Data Explorer
4. Statistics with Row Sampling
5. Box Plot of some attributes
6. Evidence that there is only one form of the pill
7. Room-Floor Consistency Check
8. Cross Table of Connection between Test Results and Medical Condition
9. Check consistency of Admission and Discharge date
10. Check Invalid Dates

## Data Visualization:

1. Distribution per age group (3 Bins)
2. Distribution per age group (5 Bins)
3. Distribution per gender
4. Distribution per Blood Type
5. Distribution per Medical Condition
6. Distribution per Hospital without data treatment
7. Distribution per Hospital with data treatment
8. Distribution per Insurance Provider
9. Distribution per Admission Type
10. Distribution per Medication
11. Distribution per Test Results
12. Number of doctors per Medical Condition
13. Average Billing Amount per Medical Condition
14. Average Billing Amount per Insurance Provider
15. Average Billing Amount per Age Group (3 Bins)
16. Average Billing Amount per Age Group (5 Bins)
17. Hospitalization Time vs Medical Condition
18. Hospitalization Time vs Average Billing Amount
19. Recurring Medical Conditions of the Unique Patient with Multiple Admissions
20. Admission Types with Age Group Distribution (3 Bins)
21. Admission Types with Age Group Distribution (5 Bins)
22. Medical Conditions with Medication Distribution
23. Average Billing Amount per Insurance Provider for each Medical Condition
24. Average Billing Amount per Insurance Provider for each Medical Condition
25. Test Results for each Medical Condition
26. Test Results for each Medication
27. Test Results per Hospitalization Time

The attributes 'name' and 'doctor' are very unique, as are the hospitals. However, my theory is that
the names of the hospitals are the first name of each hospital. (Mariana)

# ToDo

## Data Exploration and Visualization

If possible, more.

## Preprocessing

If possible, more.

## Models

### Data Treatment

Adapt each treatment to the model (leave all the paths with the attempts).

### Types of partitioning

1. Given by the professors
2. Join the professors' datasets and do the following:
    2.1 Partitioning (Hold out)
    2.2 X-Partitioner (Cross)

### Models

For each type of partitioning:

Pares   - Mariana
Ímpares - Sara

(All predictors bellow:)

#### Classification

1. Random Forest -> in progress
2. Decision Tree -> in progress
3. Naive Bayes -> in progress
4. MultiLayerPerceptron (MLP) -> in progress
5. SVM -> not viable
6. PNN -> in progress
7. PMML -> in progress
8. KNN -> in progress
9. Ruleset
10. Tree Ensemble -> in progress
11. PMML Ensemble -> in progress
12. Logistic Regression -> in progress
13. DL4J Feedforward (Classification) -> not viable
14. Fuzzy Rule Learner -> in progress

#### Regression

1. Regression -> in progress
2. Simple Regression Tree -> in progress
3. Random Forest (Regression) -> in progress
4. PMML Gradient Boosted Trees (Regression) -> in progress
5. Gradient Boosted Trees (Regression) -> in progress
6. Tree Ensemble (Regression) -> in progress
7. PMML Gradient Boosted Trees -> in progress
8. PMML Simple Regression Tree -> in progress
9. DL4J Feedforward (Regression) -> not viable

#### Segmentation, k=3 e k=2

1. k-Means -> in progress
2. k-Medoids -> in progress
3. Fuzzy c-Means -> in progress

### Results

To analyze the performance of the models, we should focus on the following points:

**Classification:**
- Accuracy
- Precision
- Recall

**Regression:**
- MAE (Mean Absolute Error)
- MSE (Mean Squared Error)
- RMSE (Root Mean Squared Error)

