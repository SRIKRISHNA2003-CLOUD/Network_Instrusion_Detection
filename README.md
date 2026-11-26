Network Intrusion Detection using Machine Learning
MCA Final-Year PBL Project — SEC D
This project classifies network-flow records as Normal Traffic (0) or Malicious Traffic (1) using the UNSW-NB15 dataset.

The notebook explores the data, trains and compares Logistic Regression, Decision Tree, and Random Forest classifiers, performs cross-validation and hyperparameter tuning, evaluates on the official test partition, saves the complete preprocessing/model pipeline, and demonstrates predictions for new compatible records.
Objectives
- Explore the UNSW-NB15 network-flow dataset and target distribution.
- Prepare numeric and categorical features using reusable preprocessing.
- Compare Logistic Regression, Decision Tree, and Random Forest.
- Evaluate accuracy, attack precision, attack recall, F1-score, and confusion matrices.
- Use stratified cross-validation and hyperparameter tuning.
- Evaluate the selected model on the official test partition.
- Save the complete fitted pipeline for later inference.
Dataset
Download the prepared UNSW-NB15 partitions from the official UNSW-NB15 dataset page:
- UNSW_NB15_training-set.csv
- UNSW_NB15_testing-set.csv
Place both CSV files in the data/ directory. The notebook also recommends consulting the feature-description file supplied with the dataset.

The prepared partitions contain 175,341 training rows and 82,332 test rows. The larger 2.54-million-record figure refers to the full raw dataset, not these prepared partitions.

The dataset is not included in this repository. Check the provider's terms and cite the dataset papers listed on the official page for academic work.
Repository structure
network-intrusion-detection/
├── Network_Intrusion_Detection_SEC_D.ipynb
├── README.md
├── requirements.txt
├── .gitignore
├── GITHUB_SETUP.md
├── data/
│   └── README.md
├── models/
│   └── README.md
└── outputs/
    └── README.md
Installation and usage
1. Clone the repository
git clone https://github.com/YOUR_USERNAME/network-intrusion-detection.git
cd network-intrusion-detection
2. Create a virtual environment
Windows PowerShell:
python -m venv .venv
.venv\Scripts\Activate.ps1
Windows Command Prompt:
python -m venv .venv
.venv\Scripts\activate
macOS / Linux:
python3 -m venv .venv
source .venv/bin/activate
3. Install dependencies
python -m pip install --upgrade pip
pip install -r requirements.txt
4. Add the dataset
data/
├── UNSW_NB15_training-set.csv
└── UNSW_NB15_testing-set.csv
5. Run the notebook
jupyter notebook
Open Network_Intrusion_Detection_SEC_D.ipynb and run the cells from top to bottom. When prompted for the CSV paths, press Enter to use the default paths under data/, or enter the paths to your downloaded files.
Workflow
1. Load the prepared training and testing partitions.
2. Inspect columns, data types, missing values, duplicates, and class distribution.
3. Explore attack categories and selected network-flow features.
4. Use label as the binary target (0 = normal, 1 = attack).
5. Exclude id, attack_cat, and label from model inputs as described in the notebook.
6. Split the official training partition into stratified training and validation subsets.
7. Preprocess numeric and categorical features in a pipeline.
8. Train and compare Logistic Regression, Decision Tree, and Random Forest.
9. Perform stratified cross-validation and hyperparameter tuning.
10. Evaluate the selected tuned model on the official test partition.
11. Save the fitted pipeline and use it for predictions on compatible new flow records.
Evaluation metrics
- Accuracy: fraction of all predictions that are correct.
- Attack precision: among records predicted as attacks, the fraction that are actual attacks.
- Attack recall: among actual attacks, the fraction detected.
- Attack F1-score: harmonic mean of attack precision and attack recall.
- Confusion matrix: counts of correct and incorrect predictions for normal and attack traffic.
For intrusion detection, false negatives (malicious records predicted as normal) are especially important. Do not interpret accuracy alone.
Model artifact
The notebook saves a fitted pipeline named network_intrusion_detector.joblib when its model-saving section is executed. Generated model artifacts are excluded from Git by default; add one deliberately only if you intend to version it and have checked its size.
Limitations
- The model expects engineered flow features in the same definitions and units as the UNSW-NB15 data. Raw packet captures cannot be passed directly to it.
- Live traffic must first be converted into compatible flow features.
- UNSW-NB15 is a benchmark dataset containing simulated attacks. Benchmark performance does not guarantee detection of new or real-world attacks.
- The notebook uses a binary target. A multiclass extension needs a separate target setup and must not use answer-derived columns as model inputs.
Academic project details
- Student name(s): Add your name(s).
- Roll number(s): Add your roll number(s).
- Course / section: MCA Final-Year PBL — SEC D.
- Instructor: Add instructor name.
- Submission date: Add date.
Acknowledgements
Dataset: UNSW-NB15, University of New South Wales Canberra. See the official dataset page for documentation and recommended academic citations.