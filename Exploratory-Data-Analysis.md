## Introduction

After defining the problem and conducting a literary analysis, the next step was to perform an Exploratory Data Analysis (EDA). The purpose of an EDA is not only to understand what a dataset contains but also examine relationships between variables and identify where to begin training a machine learning model [1]. 

One relevant research paper, "Anomaly detection of power battery pack using gated recurrent units based variational autoencoder", analyzed a dataset containing similar variables to the ones provided by the UConn Formula SAE team [2]. The machine learning process for this project is modeled after the one described in the paper, including the steps taken to preprocess and analyze the dataset. 

## Data Description

The Formula SAE team provided ten specific examples of EV test runs, each containing over seventy different variables collected at fifty millisecond intervals over approximately thirteen minutes, in addition to access to their driver recorded notes. Categories of the variables ranged from GPS measurements to acceleration statistics and battery specific values. The dataset was checked for any missing data to identify null values before going forward. Next, columns containing the same values throughout the entire drive were removed from the dataset. Since these features have zero variance, they add additional unnecessary dimensions to the data. The number of known battery faults, where the BMS reported a value of 0, were then calculated. For example, preprocessing on the eighth test run resulted in no null values, the removed of the following constant value columns: BSE Fault, TPS1 00R Fault, TPS2 00R Fault, APPS Dist Fault, DC Undervoltage, InverterTempHi, InverterTempLo, MCU LV Out of Range, MotorOverTemp, MotorOverSpeed, HWOverCurrent, CANCommandLost, PostFaultB0, PostFaultB1, PostFaultB2, PostFaultB3, InvRunFaultB5, InvRunFaultB6, InvRunFaultB7, MCU Torque Limit, Direction, BMS Disch Lim, and a total of 2037 known faults were detected. 

## Data Visualization

A Pearson Correlation Coefficient analysis was one of the techniques outlined in the referenced research paper to better understand the dataset. This graph is used for correlation analysis to select appropriate input dimensions when training the model. The goal is to find the delicate balance between providing enough information but also removing high degrees of correlation that can lead to overfitting.

A correlation threshold of 0.95 was used to determine when features were too correlated. Removing one of these variables reduces dimensionality without losing information. The script which created the graph below first computed a Pearson correlation matrix for features relating to the BMS. This was done using the corr() function in pandas which computes a pairwise correlation matrix for all columns in the DataFrame using a standard linear correlation method. The matrix was visualized using a Seaborn heatmap. Dark red colors indicate a strong positive correlation and dark blue colors a strong negative correlation. A positive correlation between two variables means they both rise and fall at the same time while a negative correlation means as one increases, the other decreases. 

<img width="512" height="391" alt="pcc" src="https://github.com/user-attachments/assets/092ea9d2-fec4-4c5a-9f19-191623736ed7" />

The following features were dropped from the dataset due to the correlation analysis: Id Feedback, Pack Current, Flux Command, Min Cell Voltage, Iq Feedback, MCU DC Current, GPS Speed, and Flux Feedback.

Additional research was conducted to identify more features to remove from the training set to improve overall accuracy and precision of the model. For example, there were three phases related to current recorded in the dataset that are also directly related to Id and Iq Feedback and therefore already represented. These three variables were removed. Additionally, it was discovered that the GPS Speed and RPM variables provide the same relative measurements. GPS is known to be noisy and unreliable in comparison with RPM, so the GPS speed was removed and this drastically improved the performance. 

### Correlation Causing Overfitting

Overfitting occurs when a model is too complicated and instead of truly learning the relationship between variables, it memorizes the noise that it is trained on. Overfitting is known to be observed in situations where datasets contain a large number of features and false relationships can be attributed between variables. Hence in trying to remove features where the same data is previously reported, the dimensionality is reduced. Other techniques often used to manage dimensionality and overfitting include regularization techniques, cross-validation, and ensemble learning. The feature selection resulting from the Pearson Correlation Coefficient and additional related relationships aim to handle this source of error [3]. 

## Conclusion 

Conducting an Exploratory Data Analysis is an instrumental step in preparing the dataset of a machine learning model. The EDA goes beyond simply inspecting the data but additionally prompts the user to understand the structure and relationships between variables. By identifying missing values, constant columns, and correlation features, only the most important information was contained in the final dataset. It did not contain the redundancy that would confuse the model. 

The visualizations like the Pearson Correlation heatmap allow for additional insight as to how the variables are related. This representation highlights features whose values are strongly correlation and those which are not. This physical display prompted the additional research to determine other variables that could be trimmed from the dataset.

The results were drastically different when training and testing a model with all the features compared to the fine-tuned set of columns. By removing an extra layer of dimensionality, the model can better understand how the variables interact and not overfit. The EDA process reinforced the importance of understanding a problem and what is provided before trying to find a solution. Initially, the team began to develop an autoencoder, but the focus was shifted shortly into the workflow due to the computational costs. This set of steps emphasized the benefit to starting with a less complex model before selected a deep neural network for example. There can be errors introduced to models easily if the dataset and other complexities are not fully understood. This is a lesson that will be applied in the future throughout this project. 

## References

1. IBM. "What is exploratory data analysis (EDA)?" https://www.ibm.com/think/topics/exploratory-data-analysis
2. C. Sun, Z. He, H. Lin, L. Cai, H. Cai & M. Gao, “Anomaly detection of power battery pack using gated recurrent units based variational autoencoder,” *Applied Soft Computing*, vol. 132, p. 109903, 2023. doi:10.1016/j.asoc.2022.109903. [ScienceDirect](https://www.sciencedirect.com/science/article/pii/S1568494622009528)
3. Geeks for Geeks. "The Relationship Between High Dimensionality and Overfitting." https://www.geeksforgeeks.org/machine-learning/the-relationship-between-high-dimensionality-and-overfitting/
