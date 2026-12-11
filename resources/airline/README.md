**MBAI Final Project | 202609 - Programming and Data Processing - MBAI-5300G** 
**Group Two: Monday, December 7, 2026**
---

**Topic 9:**
Customer Satisfaction Analysis: Utilize customer feedback and survey data to assess satisfaction levels regarding various airline services (e.g., seating, in-flight service, boarding process) and identify areas for improvement.

**Purpose as per assignment:**
This project aims to analyze airline passenger satisfaction by identifying which services have the strongest relationships with overall satisfaction. Using descriptive statistics, satisfaction group comparisons, correlation analysis, and machine learning, the project evaluates airline service performance and identifies potential improvement opportunities to provide evidence-based recommendations for airline management.

**Primary Research Question**
Which airline services are most strongly associated with overall passenger satisfaction, and which services should airlines prioritize for improvement?

**Supporting Research Questions**	
- What is the overall level of passenger satisfaction?
- Which airline services receive the highest and lowest passenger ratings?
- Which service attributes demonstrate the greatest differences between satisfied and neutral or dissatisfied passengers?
- Which airline services are most strongly associated with overall passenger satisfaction?
- How accurately can machine learning models predict passenger satisfaction using airline service ratings?
- Which airline services should management prioritize for improvement based on service performance and their relationships with passenger satisfaction?


**Data Set Used**
Airline passenger satisfaction dataset sourced from Kaggle (Source Link: https://www.kaggle.com/datasets/teejmahal20/airline-passenger-satisfaction).

Two dataset .csv files:
- Training data file name: `kaggle_train_dataset.csv` 
- Test data file name: `kaggle_test_dataset.csv`
- Training dataset: 103,904 observations.
- Test dataset: 25,976 observations.


**Analytical Methods**
- **Data exploration:** Initial inspection of datasets.
- **Data cleaning and processing:** Removal of unnecessary columns and records.
- **Exploratory data analysis:** Review of overall passenger satisfaction, travel type, and characteristics. 
- **Service rating analysis:** Evaluation and ranking of 14 airline services using average and median ratings, and percentages of low ratings.
- **Satisfaction group comparisons:** Comparing service ratings between satisfied and neutral or dissatisfied passengers.
- **Correlation analysis**: Examining relationship between individual airline services and overall passenger satisfaction. 
- **Predictive analysis:** Creation and evaluation of Random Forest and Gaussian Naive Bayes classification models using prediction accuracy and confusion matrices.
- **Importance performance analysis:** Identifying and classifying airline service improvement priorities.
- **Age group analysis:** Comparing service satisfaction gaps across four passenger age groups. 
- **SHAP analysis:** Exploring individual service contributions to Random Forest model predictions. 
- **Data visualization:** Creation of charts, comparative tables and importance performance matrix to illustrate analytical findings. 


**Python Library Requirements**
- Note: if installing libraries directly into Jupyter Notebook use %pip install instead of pip install.
```
pip install  notebook
pip install  pandas 
pip install  numpy 
pip install  matplotlib
pip install scikit-learn
pip install shap
```
```
import pandas as pd
import numpy as np
import matplotlib.pyplot as plt
import shap
from sklearn.ensemble import RandomForestClassifier
from sklearn.naive_bayes import GaussianNB
from sklearn.metrics import accuracy_score
from sklearn.metrics import confusion_matrix
```

**Setup Instructions** 
1. Install Python (3.12 recommended) from (https://www.python.org).
2. If Jupyter Notebook is not already installed, then install it using pip install notebook.
3. Open a terminal and install the required Python libraries, as specified in the Python Library Requirements section above.
4. Download and save the submitted Jupyter Notebook (MBAI-5300G\_Final-Project\_Group-2.ipynb) to your desktop or designated project folder.
5. Download and save the dataset files to the same folder:
* `kaggle_train_dataset.csv`
* `kaggle_test_dataset.csv`

***Note:*** <i>for this project and the code to function correctly, ensure both dataset files specified, and the Jupyter Notebook are located in the same directory. Meaning, ensure they are in the same space on your computer, i.e. all in your Downloads Folder, or designated Project Folder. Do not rename the dataset files.</i> 

6. Launch Jupyter Notebook and navigate to the designated project folder, and open the **MBAI-5300G\_Final-Project\_Group-2.ipynb file.**
7. Run the notebook cells in order, or you can run all the cells by selecting Run from the notebook's top menu and selecting Run All Cells. 
8. Once executed, the Jupyter Notebook will display all  analytical results, summary tables, data visualizations, machine learning models, evaluations, and SHAP analysis. 


**Project Files**
- `kaggle_train_dataset.csv` : Training dataset file 103,904 records / observations.
- `kaggle_test_dataset.csv` : Test dataset file, 25,976 records / observations.
- `MBAI-5300G_Final-Project_Group-2.ipynb` : Python code and analysis notebook.
- `MBAI-5300G_Final-Project_Group-2.html` : Python code and analysis notebook provided as HTML as a back-up.
- `MBAI-5300G_Final-PPT_Group-2.pptx` : PowerPoint presentation of the analysis and key findings. 
- `MBAI-5300G_Final-Report_Group-2.docx` : Project report document in Microsoft Word Format which summarizes entire study and key findings.
- `MBAI-5300G_Final-Report_Group-2.pdf` :  Report document in PDF format for ease of reference. This is the same as the .docx file.
- `MBAI-5300G_Final-ReadMe_Group-2.md` : Project documentation and setup guide.


**Group Member Contribution**
All group members supported and helped one another, carrying equitable portions (25%) of the workload.

Danielle Styles: 25% Contribution: coding, debugging, data-cleaning, powerpoint, presentation, report writing, read-me file

Nalin Patel: 25% Contribution: coding, debugging, data-cleaning, powerpoint, presentation, report writing, read-me file

Nikki Bhalla: 25% Contribution: coding, debugging, data-cleaning, powerpoint, presentation, report writing, read-me file

Viktoria Tumilowicz: 25% Contribution: coding, debugging, data-cleaning, powerpoint, presentation, report writing, read-me file
