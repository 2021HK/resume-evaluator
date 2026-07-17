# AI Resume Screening & Candidate Ranking System

An AI-powered resume screening application that automates candidate evaluation by comparing resumes against a job description using Large Language Models (LLMs). The system extracts structured information from both job descriptions and resumes, performs semantic skill matching, evaluates candidate suitability, and ranks applicants based on their overall compatibility with the role.

---

## Overview

Recruiters often spend significant time manually reviewing resumes to identify qualified candidates. This project streamlines the screening process by leveraging LLMs to understand both the job requirements and candidate profiles, enabling intelligent matching beyond traditional keyword-based approaches.

The application supports multiple resume formats (PDF and DOCX), generates structured candidate profiles, highlights matching and missing skills, and provides an AI-generated hiring recommendation.

---

## Features

* Extracts structured information from job descriptions using LLMs
* Parses resumes in **PDF** and **DOCX** formats
* Performs semantic skill matching instead of keyword matching
* Evaluates candidate experience and educational qualifications
* Identifies matching and missing skills
* Generates an AI-based candidate match score (0–100)
* Produces recruiter-friendly hiring insights and recommendations
* Automatically ranks candidates based on overall suitability

---

## System Architecture

```text
                      Job Description
                             │
                             ▼
                 AI Job Description Parser
                             │
                             ▼
                 Structured Job Information
                             │
                             │
 Resume (PDF / DOCX) ───────► AI Resume Parser
                             │
                             ▼
                Structured Candidate Profile
                             │
                             ▼
                AI Matching & Evaluation Engine
                             │
                             ▼
      Match Score • Skill Analysis • Hiring Recommendation
```

---

## Technology Stack

| Category               | Technologies            |
| ---------------------- | ----------------------- |
| Language               | Python 3.11             |
| LLM                    | Groq API (GPT-OSS-120B) |
| Data Validation        | Pydantic                |
| PDF Processing         | PyPDF                   |
| DOCX Processing        | python-docx             |
| Environment Management | python-dotenv           |
| Package Manager        | uv                      |

---

## Project Structure

```text
resume-evaluator/
│
├── resumes/                 # Candidate resumes
├── resume_parser.py         # Main application
├── .env                     # API key configuration
├── pyproject.toml
├── uv.lock
└── README.md
```

---

## Installation

Clone the repository:

```bash
git clone https://github.com/<your-username>/AI-Resume-JD-Evaluator.git
cd AI-Resume-JD-Evaluator
```

Create a virtual environment:

```bash
uv venv
```

Activate the environment:

### Windows

```powershell
.venv\Scripts\activate
```

### Linux/macOS

```bash
source .venv/bin/activate
```

Install project dependencies:

```bash
uv sync
```

---

## Environment Variables

Create a `.env` file in the project root directory.

```env
GROQ_API_KEY=your_api_key
```

---

## Running the Application

```bash
python resume_parser.py
```

---

## Sample Output

```text
Processing: Harsh_KushwahaResume.pdf
Score: 87

Processing: Resume_for_Freshers.docx
Score: 55

Top Candidates

HARSH KUSHWAHA
Match Score: 87%

Matching Skills:
- Python
- AWS
- C++
- SQL
- Git
- REST APIs

Missing Skills:
- Open Source Contributions
- Production Monitoring

Verdict:
Strong fit for the Software Development Engineer role.
```

---

## Potential Applications

* AI-powered Resume Screening
* Applicant Tracking Systems (ATS)
* Automated Candidate Shortlisting
* Campus Recruitment
* HR Technology Solutions
* Recruitment Process Automation

---

## Future Enhancements

* Web-based dashboard using Streamlit or FastAPI
* Batch processing for large-scale recruitment
* Export reports in CSV and Excel formats
* ATS compatibility scoring
* Multi-job description comparison
* Recruiter analytics dashboard
* Docker containerization
* Database integration for candidate management

---

## License

This project is released under the MIT License. You are free to use, modify, and distribute it in accordance with the license terms.

---

## Author
Harsh Kushwaha

