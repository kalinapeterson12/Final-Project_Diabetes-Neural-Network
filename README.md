# Logistic vs Neural Network for Diabetes 130 Data
Data Source: https://archive.ics.uci.edu/dataset/296/diabetes+130-us+hospitals+for+years+1999-2008 

In this project I predicted whether or not a patient would be readmitted to the hospital within 30 days of discharge. Early readmission is a major issue facing hospitals that leads to added hospital and patient costs. I built a baseline logistic model and compared it to a neural network. 


|            |   **Baseline (Logistic Regression)** |  **Final Neural Network** |
| -------------- | -------------: | -------------: |
| Train ROC-AUC  |  0.658 | 0.660 |
| Test ROC-AUC  |  0.641 | 0.642 |

For this scenario, the logistic model worked better. Though the neural network had a higher ROC-AUC score, there is not a significant enough difference between the success of the neural network and the logistic regression to justify the added compuational costs for constructing a more complex model. Based on how close the scores are, the logistic regression (the baseline model) would be sufficent in practice.

