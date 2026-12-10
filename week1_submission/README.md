# Skill Nexis — Week 1 Submission

This folder contains Assignment 1 and a Python mini-project designed to cover both descriptions visible in the supplied material:

- **Downloaded PDF:** AI Text Summarizer notebook with selectable summary length, empty/long-input handling, and five factual-accuracy evaluations.
- **Portal:** AI Writing Assistant using OpenAI or Gemini, with blog, email, code explanation, and social-post templates, temperature controls, and output formatting.

Because the instructions conflict, this combined project exposes both summarization and writing modes. Confirm with Skill Nexis which one they expect as the primary mini-project before submission if possible.

## Contents

- `assignment1.md` — responses to all five prompt design and evaluation tasks.
- `mini_project/app.py` — Streamlit UI for both requirements.
- `mini_project/summarizer.ipynb` — runnable notebook version of the PDF summarizer.
- `mini_project/evaluation.md` — five examples, expected facts, evaluation rubric, and result recording table.
- `mini_project/requirements.txt` — Python dependencies.
- `mini_project/.env.example` — API key setup template.

## Run the app

1. Install Python 3.10 or newer.
2. In a terminal, enter the `mini_project` folder.
3. Create and activate a virtual environment (optional but recommended).
4. Run `pip install -r requirements.txt`.
5. Copy `.env.example` to `.env` and add either an OpenAI or Gemini API key.
6. Run `streamlit run app.py`.

The app uses only the selected provider. API calls may incur charges under the provider account. Do not commit `.env` or API keys.

## Before submitting

- Run the notebook top to bottom and record the generated outputs and factual-accuracy judgments in `evaluation.md`.
- Run the app and try each mode, empty input, long input, all five writing templates, temperature, and output format.
- Replace the evaluation placeholders with actual results from your selected model. The reference checks in the document are expected facts, not fabricated model outputs.
- Upload the folder to a GitHub repository or another portal-approved host and submit its share URL in Skill Nexis.
