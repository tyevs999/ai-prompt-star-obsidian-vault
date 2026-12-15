# Project Overview

## Name
AI Prompt Star

## Purpose
A small Flask web app that helps people get better results from AI by providing:
- ready-to-use prompt templates
- real sample input data for each prompt
- example outputs ("what good looks like")
- one-click links to test prompts in major AI engines

## Target users
- Professionals who use AI occasionally but don't know how to prompt well
- Marketers, writers, developers, students, small business owners
- Anyone who wants a copy-paste starting point instead of a blank chat box

## Tech stack
- Python 3 + Flask
- Jinja2 templates
- Plain CSS (no build step)
- Pytest for tests

## Key routes
- `/` — prompt library (search + category filter)
- `/prompts/<id>` — prompt detail (template, sample input/output, tips, engine links)
- `/roadmap` — product roadmap
- `/health` — health check

## Local run
```bash
cd "ai prompt star"
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
python app.py
```

## Status
- MVP scaffolded and tested (2026-12-14)
- 12 curated prompts across 6 categories
- 5 AI engine test links per prompt
