# Fake-job-detector
# 🛡️ JobShield AI – Fake Job Posting Detector

JobShield AI is a machine learning–powered web application that helps identify fraudulent job postings. Users submit job details, and the system returns a prediction score indicating whether the posting appears genuine or suspicious.

🔗 **Live Demo:** https://fake-job-detector-bkib.onrender.com


📘 **API Docs:** https://fake-job-detector-bkib.onrender.com/docs

## Problem Statement
Online job scams are increasingly common and often target job seekers with fake opportunities. JobShield AI offers a quick way to assess a posting's authenticity before applying.

## Features
- Job Authenticity Analyzer with a model prediction score
- Dashboard tracking total jobs checked, fake jobs detected, and genuine jobs
- Recent analysis history
- Input fields for job title, company profile, description, requirements, employment type, experience level, education, and additional information
- Flags for remote work, company logo, and screening questions
- Interactive API documentation

## Tech Stack
- **Language:** Python
- **Machine Learning:** [Scikit-learn / model used]
- **Backend:** [FastAPI]
- **Frontend:** HTML, CSS, JavaScript
- **Deployment:** Render

## How It Works
1. The user enters the job posting details.
2. The input is preprocessed and passed to the trained model.
3. The model generates a prediction score.
4. The result is displayed as genuine or suspicious.

## Future Improvements
- Improved model accuracy with larger datasets
- Explanations of the factors behind each prediction
- Persistent analysis history

## Disclaimer
This tool provides an automated prediction and should be used as a guide, not as a definitive judgment.