# Synthetic Survey Studio

## What it teaches

Synthetic Survey Studio lets students design a full market-research survey and run it
against ~2,000 AI "digital twin" respondents — personas built from a real academic dataset
of human survey responses (Twin-2K-500) — instead of recruiting an actual human panel.
Students build their survey in a guided question-builder (multiple choice, checkboxes,
scale, ranking, matrix/grid questions, etc.), select a sample of digital twins to "respond,"
and the app uses Claude to generate realistic, structured answers for each one in character.
Results are compiled into a dashboard with per-question charts, demographics breakdowns,
and exportable reports, plus an AI-generated review of the survey's own design.

It teaches the full survey-research workflow — design, field, analyze, revise — in a single
class period, for under $4 per student for a full 100-respondent run plus an AI design
review, and with no real-world respondent burden — not realistic with an actual human
panel on a course timeline.

## Course context

MKT 618

## How it was made

Built and maintained by Madiha Chowdhury as a standalone application (Streamlit + Python,
Postgres, Claude API) — not built from this repo's starter template. Code and full project
history live in a separate repository, owned by the author; this folder links out to it
rather than embedding the app here.

Live app: https://synthetic-survey-studio.streamlit.app
Source code: https://github.com/madihakc/synthetic-survey-response-generator

## Known issues

None currently blocking classroom use. Access is restricted to approved students/staff via
sign-in; reach out to the author (madihakc@umich.edu) for access.
