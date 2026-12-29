# AI Resume Evaluator

**Ranks a folder of resumes against a job description, with a score and reasons for each candidate.** A command-line tool.

`Python` `Groq` `LLaMA 3.3 70B` `Pydantic`

## Highlights

- **Structured output:** the job, each resume and each match are validated with Pydantic models, so a badly shaped reply is caught and not used.
- **Reads PDF, DOCX and TXT**, including tables in Word files.
- **Explains the score:** matching and missing skills, strengths, weaknesses, a verdict and questions for the interview.
- **Handles rate limits** by waiting and retrying.

## How it works

```mermaid
flowchart LR
  J[Job description] -->|LLM call| JD[Job model]
  R[Each resume] -->|LLM call| RM[Resume model]
  JD --> M{LLM call:<br/>compare}
  RM --> M
  M --> O[Score 0 to 100<br/>and reasons] --> K[Ranked list]
```

## Run it

You need Python 3.10 or later and a free [Groq API key](https://console.groq.com/keys).

```bash
git clone https://github.com/purvajitpatil/Ai_Engineer_Purvajit.git
cd Ai_Engineer_Purvajit
pip install groq pypdf python-docx python-dotenv pydantic
echo "GROQ_API_KEY=your_key" > .env

python week1/day2/main.py              # software engineer job
python week1/day2/main.py ml           # also: sde, fullstack, devops
```

Six made-up sample resumes are in `week1/day2/resumes/`. Add your own there, or edit the `job_description_*.txt` files next to `main.py`. The tool prints the two best and the two weakest matches.

## Project structure

```
week1/day1/    first calls to a language model
week1/day2/    the resume evaluator, job descriptions and sample resumes
```

## Limits

- Scores come from a language model. They vary between runs, can be biased, and have not been compared with human ratings, so do not use them alone to decide about people.
- Resume text is sent to Groq.
- No automated tests yet.
