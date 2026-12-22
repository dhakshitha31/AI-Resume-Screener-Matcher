# AI Resume Screener & Matcher
An NLP and Machine Learning-based project that analyzes resumes and ranks them according to their similarity with a given job description. The project helps simplify the initial resume screening process by identifying the most relevant resumes for specific job roles.

## Project Overview
Recruitment teams often receive a large number of resumes for a single job opening. Manually reviewing every resume can be time-consuming.
This project uses Natural Language Processing (NLP) and text similarity techniques to compare resume content with job descriptions and rank resumes based on their relevance.
The project uses a resume dataset containing multiple professional categories and tests matching performance across different job roles.

## Tools and Technologies
* Language: Python 3
* Data Manipulation & Analysis: Pandas, NumPy
* Natural Language Processing: Text Cleaning and Preprocessing
* Feature Extraction: TF-IDF Vectorization
* Similarity Measurement: Cosine Similarity
* Data Visualization: Matplotlib, Seaborn
* Environment: Jupyter Notebook (Anaconda)

## Key Questions Explored
-How can resume text be cleaned and preprocessed for analysis?
-How can resumes be converted into numerical features using TF-IDF?
-How can cosine similarity measure the relevance between resumes and job descriptions?
-Which resumes have the highest similarity scores for a given job role?
-How does the resume matching system perform across different job descriptions?

## Key Findings & Project Outcomes
* Resume Matching: Implemented a content-based matching approach to compare resumes with job descriptions.
* Resume Ranking: Ranked resumes based on their calculated similarity scores.
* Duplicate Handling: Identified and removed duplicate resume records to avoid repeated entries in matching results.
* Job Role Testing: Tested the matching system using Python Developer, Data Analyst, and Web Developer job descriptions.
* Visualization: Created charts to compare the highest matching scores across different job roles.

## Project Workflow
1. Collect and load resume dataset.
2. Explore and understand the dataset.
3. Clean and preprocess resume text.
4. Remove duplicate resumes.
5. Convert text into numerical features using TF-IDF.
6. Calculate similarity using Cosine Similarity.
7. Rank resumes based on job descriptions.
8. Visualize matching scores.

## Job Roles Tested
- Python Developer
- Data Analyst
- Web Developer

## Important Note
The matching score represents text similarity between a resume and a job description. It is not a prediction of hiring probability or model accuracy.

## Dataset
The project uses a resume dataset for experimentation. The original CSV dataset is not included in this public repository to protect personal information.

## Project Structure
* resume_screening.ipynb — Complete Jupyter Notebook containing data exploration, text preprocessing, TF-IDF vectorization, cosine similarity, resume ranking, and visualizations.
* README.md — Project documentation.

## How to Run Locally
1. Clone or download this repository.
2. Open the resume_screening.ipynb file using Jupyter Notebook or JupyterLab.
3. Install the required Python libraries if they are not already installed.
4. Place the permitted resume dataset in the project directory.
5. Update the dataset filename in the notebook if necessary.
6. Run all notebook cells sequentially using Cell → Run All.

## Project Status
Completed – Initial Prototype
