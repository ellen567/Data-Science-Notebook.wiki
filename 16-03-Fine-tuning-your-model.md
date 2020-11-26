## 01 Classification metrics
### Accuracy
- Fraction of correctly classified samples
- vulnerable to **class imbalance**
### Confusion matrix
|| Predicted: Spam Email| Predicted: Real Email|
|:----:|:----:|:----:|
|Actual: Spam| True Positive| False Negative|
|Actual: Real| False Positive| True Negative|

- Accuracy
    - `(tp + tn) / (tp + tn + fp + fn)`
- Precision
    - ` tp / (tp + fp )`
    - High: not many real emails predicted as spam
- Recall
    - ` tp / (tp + fn) `
    - High: predicted most spam emails correctly
- F1score
    - ` 2 - (precision*recall) / (precision+recall)`
### Confusion matrix in scikit-learn
```python3
# necessary modules
from sklearn.metrics import classification_report
from sklearn.metrics import confusion_matrix
```
```python3
# Create training and test set
X_train, X_test, y_train, y_test = train_test_split(X, y, test_size=0.4, random_state = 42)

# Instantiate a k-NN classifier: knn
knn = KNeighborsClassifier(n_neighbors = 6)

# Fit the classifier to the training data
knn.fit(X_train, y_train)

# Predict the labels of the test data: y_pred
y_pred = knn.predict(X_test)

# Generate the confusion matrix and classification report
print(confusion_matrix(y_test, y_pred))
print(classification_report(y_test, y_pred))
```
```
[[176  30]
 [ 52  50]]
             precision    recall  f1-score   support

          0       0.77      0.85      0.81       206
          1       0.62      0.49      0.55       102

avg / total       0.72      0.73      0.72       308
```
## 02 Logistic Regression and the ROC curve
### Logistic Regression for binary classification
- outputs probabilities
- If 'p' is greater than 0.5: The data is labeled '1, otherwise 0
    - threshold here : 0.5
### Logistic regression in scikit-learn
- module
```python3
from sklearn.linear_model import LogisticRegression
```
- fit, predict etc. just like other models

### The ROC curve
- What happens if we vary the threshold?
- True Positive Rate = Recall
- False Positive Rate = FP / (FP + TN)
> Say you have a binary classifier that in fact is just randomly making guesses. It would be correct approximately 50% of the time, and the resulting ROC curve would be a diagonal line in which the True Positive Rate and False Positive Rate are always equal. 

![](https://raw.githubusercontent.com/ellen567/picEllen/master/img/1603a.png)

### Plot an ROC curve
```python3
# Import necessary modules
from sklearn.metrics import roc_curve

# Compute predicted probabilities: y_pred_prob
y_pred_prob = logreg.predict_proba(X_test)[:,1]

# Generate ROC curve values: fpr, tpr, thresholds
fpr, tpr, thresholds = roc_curve(y_test, y_pred_prob)

# Plot ROC curve
plt.plot([0, 1], [0, 1], 'k--')
plt.plot(fpr, tpr)
plt.xlabel('False Positive Rate')
plt.ylabel('True Positive Rate')
plt.title('ROC Curve')
plt.show()
```
## 03 Area under the ROC curve - AUC

## 04 Hyperparameter tuning

