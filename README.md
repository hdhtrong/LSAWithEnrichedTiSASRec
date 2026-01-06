\# LSAWithEnrichedTiSASRec



\## Source Code Description and Experimental Results



This repository contains the implementation of a hybrid recommendation framework that combines \*\*Latent Semantic Analysis (LSA)\*\* with \*\*sequential recommendation models\*\*, including \*\*SASRec\*\*, \*\*TiSASRec\*\*, and \*\*EnrichedTiSASRec\*\*.



---



\## 1. Source Code Structure



Before running the code, make sure you have mounted the correct working directory in Google Drive.  

For example: /content/drive/MyDrive/research/LSAWithEnrichedTiSASRec





\### Project Structure

\### Project Structure



LSAWithEnrichedTiSASRec/

│

├── data/

│ ├── Books.csv

│ ├── Books\_metadata.csv

│ └── ...

│

├── SASRec/

├── TiSASRec/

├── EnrichedTiSASRec/

│

├── 01. RawData\_Preprocess.ipynb

├── 02. LSA\_Data\_Preprocess.ipynb

├── 03. Group\_Users\_By\_LSA.ipynb

├── 04. Generate\_LSARecommendationFromSimiUsers.ipynb

├── 05. SASRec\_Model\_Evaluation.ipynb

├── 06. LSA\_SASRec\_Combination.ipynb

│

└── README.md



\### Folder Description



\- \*\*data/\*\*  

&nbsp; Stores the raw datasets, including:

&nbsp; - Rating data (e.g., `Books.csv`)

&nbsp; - Metadata (e.g., `Books\_metadata.csv`)



\- \*\*SASRec, TiSASRec, EnrichedTiSASRec/\*\*  

&nbsp; Contain source code and processed data to train each sequential recommendation model independently.  

&nbsp; \*(The data in these folders is copied from the `data/` directory.)\*



\- \*\*Google Colaboratory notebooks\*\*  

&nbsp; A sequence of notebooks used to preprocess data, train the LSA model, and integrate it with sequential recommendation models.



\- \*\*README.md\*\*  

&nbsp; Provides guidelines, project structure, and an overview of the experimental pipeline.



---



\## 2. Training and Processing Pipeline



The notebooks are organized according to the processing and training workflow.  

\*\*Note:\*\* Sequential models (SASRec, TiSASRec, EnrichedTiSASRec) are trained separately in their respective folders.



\### Processing Steps



1\. \*\*01. RawData\_Preprocess.ipynb\*\*  

&nbsp;  Preprocesses rating data and metadata to generate datasets for:

&nbsp;  - Sequential recommendation models  

&nbsp;  - The LSA model



2\. \*\*02. LSA\_Data\_Preprocess.ipynb\*\*  

&nbsp;  Reads the rating dataset and cleans product titles (e.g., Books or Clothes).



3\. \*\*03. Group\_Users\_By\_LSA.ipynb\*\*  

&nbsp;  Groups similar users based on encoded product titles using LSA.  

&nbsp;  - Output: A file containing user groups  

&nbsp;  - The first column represents the root user, followed by similar users.



4\. \*\*04. Generate\_LSARecommendationFromSimiUsers.ipynb\*\*  

&nbsp;  Trains the LSA model, encodes product titles, and stores the encoded representations for later use.



5\. \*\*05. SASRec\_Model\_Evaluation.ipynb\*\*  

&nbsp;  Loads trained sequential models and evaluates their recommendation performance.  

&nbsp;  The same evaluation procedure is applied to:

&nbsp;  - SASRec  

&nbsp;  - TiSASRec  

&nbsp;  - EnrichedTiSASRec



6\. \*\*06. LSA\_SASRec\_Combination.ipynb\*\*  

&nbsp;  Loads a trained sequential model and the trained LSA model, then combines them into a \*\*hybrid recommendation model\*\*.  

&nbsp;  The hybrid model performance is evaluated accordingly.



&nbsp;  The same combination strategy is applied to:

&nbsp;  - LSA + SASRec  

&nbsp;  - LSA + TiSASRec  

&nbsp;  - LSA + EnrichedTiSASRec  



&nbsp;  The overall architecture of the hybrid recommendation framework is illustrated in the corresponding figure in the report.



---



\## Notes



\- For \*\*Notebook 06\*\*, please change the runtime to \*\*T4 GPU\*\* before execution.

\- All experiments are designed to be reproducible using \*\*Google Colaboratory\*\*.



---





