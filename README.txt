DESCRIPTION
Review Trust Shield is a Streamlit web app that helps users explore Yelp-style reviews at two levels:
(1) a restaurant dashboard that aggregates review authenticity signals and visualizes trends, and
(2) a single-review scorer that assigns a fake/suspicious probability with a calibrated authenticity score.

The app loads pre-trained machine learning artifacts (XGBoost + TF-IDF, with an optional DistilBERT hybrid
stack) and applies them to a preprocessed dataset of reviews. Restaurant search is performed by joining
restaurant IDs to business names via a lightweight, precomputed mapping file.

INSTALLATION
 
NOTE: Use Python 3.11. Python 3.13 will break some dependencies.
 
Step 1 - Create a virtual environment:
 
    conda create -n review-env python=3.11 -y
    conda activate review-env
 
Step 2 - Install all required packages:
 
    pip install -r requirements.txt
 
Step 3 - Mac users only (needed for XGBoost to run):
 
    brew install libomp
 
    Don't have Homebrew? Run this first:
    /bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
 
Step 4 - Download the data and model files and place them in the CODE folder.
These are too large for GitHub so we're hosting them on Google Drive:
 
    https://drive.google.com/file/d/12wAkWwUNIe99DVSYapDeg2fA83KFj0ca/view
 
    You will need these files in the same folder as ui.py:
    - yelpData_preprocessed_new.csv  (the dataset, about 932 MB)
    - fake_review_model.pkl          (our trained XGBoost model)
    - tfidf_vectorizer.pkl           (TF-IDF vectorizer)
 
 
===========================================================================
EXECUTION
===========================================================================
 
Step 1 - Make sure you are in the CODE folder and your environment is active:
 
    cd CODE/
    conda activate review-env
 
Step 2 - Launch the app:
 
    streamlit run ui.py
 
    It will open in your browser at http://localhost:8501 automatically.
    The first load takes about 30-60 seconds because of the large dataset,
    just give it a moment.
 
Step 3 - Try it out:
 
    - Type any restaurant name in the search bar and hit Enter
    - You will see the Trust Shield rating vs the reported rating,
      suspicion level, and total reviews analysed
    - Check out the three tabs:
        * Rating Trajectory: reported vs AI-adjusted ratings over time
        * Risk Factor Decomposition: which signals are most suspicious
        * Authenticity Score Distribution: histogram of all review scores
    - Scroll down to see the most suspicious review for that restaurant
      with a SHAP bar chart explaining exactly why it was flagged
    - Use the sidebar to paste any review text and get an instant
      authenticity score with feature-level explanations

      TROUBLESHOOTING
      - App loads but main panel is blank -> the CSV is still loading, wait
  30-60 seconds and do not refresh
 
    - "No such file or directory: fake_review_model.pkl" -> make sure you
  downloaded the model files from the Drive link and placed them in
  the same folder as ui.py


  