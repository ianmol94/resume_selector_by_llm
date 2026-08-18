# Resume Parser

An LLM-powered resume parser that analyzes a job description and extracts structured information such as required skills, preferred skills, education requirements, experience requirements, and responsibilities.

The project uses the **Groq API** to process job descriptions and resumes and converts unstructured text into structured JSON data.

## Features

* Parse job descriptions using an LLM
* Extract required and preferred skills
* Identify education requirements
* Extract minimum experience requirements
* Extract key job responsibilities
* Parse PDF resumes
* Parse DOCX resumes
* Generate structured JSON output
* Use environment variables to securely store API credentials

## Tech Stack

* **Python**
* **Groq API**
* **python-dotenv**
* **pypdf**
* **python-docx**

## Project Structure

```text
day5/
├── resume_parser.py
├── requirements.txt
├── .gitignore
└── README.md
```

## Setup

### 1. Clone the repository

```bash
git clone https://github.com/ianmol94/resume_selector_by_llm.git
cd resume_selector_by_llm
```

### 2. Create a virtual environment

```bash
python -m venv .venv
```

Activate it on Linux/macOS:

```bash
source .venv/bin/activate
```

### 3. Install dependencies

```bash
python -m pip install -r requirements.txt
```

If `requirements.txt` is not available, install the required packages manually:

```bash
python -m pip install groq python-dotenv pypdf python-docx
```

### 4. Configure the Groq API key

Create a `.env` file in the project directory:

```env
GROQ_API_KEY=your_groq_api_key
```

Do not commit the `.env` file to GitHub.

The application loads the API key using `python-dotenv`.

## Usage

Run the parser with:

```bash
python resume_parser.py
```

The application processes the provided job description/resume and returns structured information such as:

```json
{
  "role": "Software Development Engineer I",
  "required_skills": [],
  "preferred_skills": [],
  "minimum_experience": null,
  "education_requirements": [],
  "responsibilities": []
}
```

## How It Works

The basic pipeline is:

```text
Job Description / Resume
          ↓
     Text Extraction
          ↓
       Groq LLM
          ↓
 Structured Output
          ↓
Resume / Job Requirements
```

The LLM is instructed to extract relevant information and return it in a predefined structured format.

## Environment Variables

| Variable       | Description                         |
| -------------- | ----------------------------------- |
| `GROQ_API_KEY` | API key used to access the Groq API |

## Notes

* Keep API keys and other secrets in `.env`.
* Do not commit resumes containing personal information unless you intentionally want them public.
* The model used by the application should be configured in `resume_parser.py`.

## Future Improvements

* Add resume-to-job-description matching
* Calculate a resume compatibility score
* Identify missing skills from a resume
* Generate personalized resume improvement suggestions
* Add support for more document formats
* Build a web interface using Streamlit or FastAPI
* Add automated evaluation of extracted information

## Learning Goals

This project was built as part of an LLM application development workflow and focuses on:

* Working with LLM APIs
* Structured LLM outputs
* Prompt engineering
* Environment variable management
* PDF and DOCX text extraction
* Building practical LLM pipelines
* Integrating multiple Python libraries into an application

## License

This project is for educational and experimental purposes.
