# YouTube Like Count Predictor

A machine learning-based tool for predicting the like count of YouTube videos.  
The project uses a Random Forest model trained on a dataset of approximately **350,000 videos**. Various techniques such as feature engineering, data cleaning, feature selection, and preprocessing were applied to improve prediction accuracy.

---

# Report

The file `report.pdf` contains a detailed explanation of:
- Data collection
- Feature engineering
- Data preprocessing
- Model training
- Evaluation techniques
- Prediction results

---

# Tools & Libraries Used

- Python 2.7
- Pandas
- Scikit-learn
- NumPy
- Jupyter Notebook

---

# Project Structure

```bash
Youtube-Like-Prediction/
│
├── data/
├── dataset/
├── images/
├── model/
├── notebook/
├── README.md
├── requirements.txt
└── report.pdf
# Installation & Setup
      1. Clone the Repository
      git clone https://github.com/OmPrakashP22/Youtube-Like-Prediction.git
      cd Youtube-Like-Prediction
      2. Create Virtual Environment
      Windows
      pip install virtualenv
      virtualenv venv
      venv\Scripts\activate
      pip install -r requirements.txt
      Linux / macOS
      sudo pip install virtualenv
      virtualenv venv
      source venv/bin/activate
      pip install -r requirements.txt
      Running the Project

There are two methods for generating predictions.

Method 1 — Train the Model

Move to the model directory:

cd model

Train the Random Forest model:

python train_model.py

Training takes approximately 18 minutes depending on system performance.

After training, a file named model-final will be generated.

Run prediction:

python predict.py <video_id_1> <video_id_2> <video_id_3>

Example:

python predict.py dOyJqGtP-wU ASO_zypdnsQ wEduiMyl0ko
Method 2 — Use Pretrained Model

Download the pretrained model and extract it into the model/ folder.

After extracting:

cd model
python predict.py <video_id_1> <video_id_2>

Example:

python predict.py vid1 vid2 vid3

Maximum supported input: 40 YouTube Video IDs per run.

Data Collection Scripts

The data/ folder contains scripts used for collecting YouTube data using the YouTube API.

cd data
get_IDS.py

Extracts YouTube Video IDs from different categories between 2010–2016 using the YouTube Search API.

Features:

Collects approximately 22,000–24,000 video IDs per category
Saves results in Pickle format

Run:

python get_IDS.py
scrape_video.py

Collects video metadata and attributes using the extracted video IDs.

Run:

python scrape_video.py
scrape_channel.py

Collects channel-related information for all channels present in the dataset.

Run:

python scrape_channel.py
scrape_social.py

Extracts social media links associated with channels/videos.

Run:

python scrape_social.py
Notebook Files

The notebook/ directory contains Jupyter notebooks used for:

Data cleaning
Data preprocessing
Feature engineering
Dataset merging

Launch notebook server:

jupyter notebook
FeatureEngineering.ipynb

Contains implementation for creating derived and engineered features.

DataProcessing.ipynb

Contains:

Missing value handling
Encoding
Cleaning
Data transformation
Dataset Information

Processed datasets are available in:

dataset/data.csv
dataset/data_final.csv
data.csv → intermediate processed dataset
data_final.csv → final dataset used for model training
Model Scripts

The model/ folder contains all scripts related to:

Training
Hyperparameter tuning
Prediction
model_grid.py

Performs:

Grid Search
Cross Validation
Hyperparameter tuning

Run:

python model_grid.py
train_model.py

Trains the Random Forest model using:

dataset/data_final.csv

Run:

python train_model.py

Due to bootstrap sampling in Random Forest, prediction accuracy may vary slightly between runs.

predict.py

Predicts YouTube video like counts and displays:

Predicted likes
Difference
Error rate

Run:

cd model
python predict.py <video_ids>

Example:

python predict.py vid1 vid2 vid3
Known Issues

A common issue occurs during the Pickle serialization/deserialization process, which can occasionally lead to:

Minor information loss
Slight variations in predictions

More details:
https://scikit-learn.org/stable/model_persistence.html

Report Preview
Sample Images

Author

OmPrakashP22