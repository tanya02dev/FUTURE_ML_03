# Resume Screening System Using NLP

## Project Overview

Recruitment teams often receive a large number of resumes for a single job opening, making manual screening time-consuming and difficult to perform consistently.

This project develops an NLP-based Resume Screening System that analyzes resumes, compares them with a given job description, ranks candidates based on relevance, and identifies missing skills.

The system combines text similarity techniques with skill-based matching to provide a more meaningful candidate ranking approach.

---

## Problem Statement

Manual resume screening can be inefficient when handling large numbers of applicants. Important skills may be overlooked, and matching candidates with job requirements can require significant time and effort.

This project aims to automate the initial screening process using Natural Language Processing techniques to identify relevant candidates and highlight skill gaps.

---

## Objectives

- Clean and preprocess resume text using NLP techniques
- Extract relevant skills from resumes
- Allow users to provide a custom job description
- Automatically identify required skills from the job description
- Compare resumes with job requirements
- Rank candidates based on relevance
- Identify missing skills for each candidate

---

## Features

- Resume text preprocessing
- Skill extraction from resume content
- Job description-based candidate matching
- TF-IDF based text vectorization
- Cosine similarity calculation
- Skill matching score calculation
- Combined candidate ranking score
- Missing skill identification
- Candidate ranking visualization

---

## Technologies Used

- Python
- Pandas
- NumPy
- NLTK
- spaCy
- Scikit-learn
- Matplotlib

---

## Dataset

This project uses the **Resume.csv** dataset obtained from Kaggle.

Before running the notebook:

1. Download the **Resume.csv** dataset from its original Kaggle source.
2. Create a folder named `dataset` in the project root (if it does not already exist).
3. Place the dataset file inside the folder so that the project structure is:

```text
FUTURE_ML_03/
│
├── dataset/
│   └── Resume.csv
│
├── notebooks/
│   └── Resume_Screening_System_NLP.ipynb
│
├── README.md
├── requirements.txt
└── .gitignore
```
---

## Methodology

The project workflow consists of the following steps:

### 1. Data Loading

- Import and explore the resume dataset.
- Understand the dataset structure and available information.

### 2. Text Preprocessing

- Convert text into a cleaner format.
- Remove unwanted characters and unnecessary words.
- Prepare resume text for further analysis.

### 3. Skill Extraction

- Extract skills from resumes using a predefined skill dictionary.
- Identify relevant technical and professional skills mentioned in resume content.

### 4. Job Description Analysis

- Allow users to provide a custom job description.
- Automatically extract required skills from the given job description.

### 5. Resume Matching Using TF-IDF

- Convert resume text and job descriptions into numerical vectors using TF-IDF.
- Calculate cosine similarity to measure similarity between resumes and job requirements.

### 6. Skill Matching

- Compare extracted resume skills with required skills from the job description.
- Generate a skill matching score based on overlapping skills.

### 7. Candidate Ranking

- Combine text similarity and skill matching scores.
- Rank candidates based on their overall relevance to the job description.

### 8. Missing Skill Identification

- Identify required skills that are not present in each candidate's resume.
- Highlight possible skill gaps for candidates.

---

## How to Run the Project

### 1. Clone the Repository

### 2. Install Required Libraries

```bash
pip install -r requirements.txt
```
### 3. Download spaCy Language Model

```bash
python -m spacy download en_core_web_sm
```
### 4. Launch and Open the Notebook

Navigate to:
```bash
notebooks/Resume_Screening_System.ipynb
```
Run all notebook cells in order.

### Results

The system provides:

- Ranked candidate resumes based on relevance to the job description
- Similarity scores between resumes and job requirements
- Skill matching scores
- Missing skills for each candidate

The final ranking helps identify candidates whose skills and experience align better with the provided job description.

## Insights and Observations

Combining text similarity with skill matching provides a more meaningful candidate ranking compared to using text similarity alone.
Candidates with stronger overlap between extracted skills and job requirements receive higher ranking scores.
Missing skill analysis provides additional information about potential skill gaps.
The system can be adapted for different roles by changing the job description input.

---

## Author

### **Tanya Balu**<br>
BE Computer Science <br>
Machine Learning Intern – Future Interns

This project was completed as part of the **Future Interns Machine Learning Internship (ML Track)** to demonstrate the application of Natural Language Processing (NLP) techniques for resume screening and candidate ranking.
