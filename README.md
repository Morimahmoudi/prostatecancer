### Prediction of Cardio-Oncology Diseases Using Human Plasma Proteomics Data

** Author: Morteza Mahmoudi**

#### Executive summary
This project aims to develop a machine learning-based approach to distinguish among four key patient groups based on plasma proteomics data. Specifically, the goal is to identify protein signatures that can differentiate:
1.	Patients with cardiac atherosclerosis and non-metastatic prostate cancer
2.	Patients with cardiac atherosclerosis and metastatic prostate cancer
3.	Patients without cardiac atherosclerosis and with non-metastatic prostate cancer
4.	Patients without cardiac atherosclerosis and with metastatic prostate cancer
Identifying such biomarkers can facilitate early diagnosis, personalized treatment strategies, and improve patient outcomes.

#### Rationale
Early detection of complex co-morbidities such as cardiovascular diseases and cancers is critical for effective treatment and improved survival rates. Blood-based proteomics offers a minimally invasive approach to uncover molecular markers associated with these conditions. By analyzing protein patterns in plasma samples, we can potentially identify biomarkers that signal disease presence or progression before clinical symptoms manifest. This approach aims to contribute to the field of cardio-oncology, where the intersection of cardiovascular health and cancer treatment warrants careful monitoring and early intervention.

#### Research Question
Can we utilize proteomics data obtained from blood samples to develop a classification model that accurately predicts and distinguishes between different cardio-oncological conditions? More specifically:
•	Are there specific proteins or proteomic signatures that can reliably differentiate between these patient groups?
•	Can machine learning models, such as LASSO regression, effectively identify these discriminative features?

#### Data Sources
•	The primary dataset comprises plasma proteomics profiles obtained via nanomedicine protein corona analysis.
•	The dataset is provided in the project folder as:
"MM-Data_BUP_35Samples.xlsx"
•	The dataset includes measurements from 35 samples across the four patient groups, with multiple protein features measured for each sample.

#### Methodology
•	Feature Selection & Classification: We employed the Least Absolute Shrinkage and Selection Operator (LASSO) regression, a regularization method that performs both feature selection and classification to identify the most relevant protein features.
•	Evaluation: Model performance was assessed using confusion matrix analysis to determine accuracy and the ability to correctly classify patient groups.

#### Results
•	The LASSO-based classification achieved an overall accuracy of approximately 80% in distinguishing patients with cardiac atherosclerosis from those with metastatic prostate cancer.
•	The confusion matrix indicates promising discriminative power, highlighting specific proteins that contribute most to the classification.
•	We also identified the top proteins, which can be considered as potential biomarkers, for each classes of the disease:
1-	Patients with cardiac atherosclerosis and non-metastatic prostate cancer (1 protein)
2-	Patients with cardiac atherosclerosis and metastatic prostate cancer (7 proteins)
3-	Patients without cardiac atherosclerosis and with non-metastatic prostate cancer (8 proteins)
4-	Patients without cardiac atherosclerosis and with metastatic prostate cancer (1 protein)


#### Next steps
Incorporation of a larger cohort, potentially involving more diverse patient samples, to improve model robustness and also to identify which of the proteins can be considered as potential biomarkers.

#### Outline of project

The code is available in this notebook: Capstone2-final.ipynb

##### Contact and Further Information
For access to the proteomics database, detailed methodology, or collaboration inquiries, please contact:
Morteza Mahmoudi
Email: mahmou22@msu.edu

