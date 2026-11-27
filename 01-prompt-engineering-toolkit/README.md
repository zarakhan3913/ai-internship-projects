# Project 01: Prompt Engineering Toolkit

A tested library of **15 prompts for backend developer tasks**, built from a real job description. Each task compares a weak prompt with an improved one and analyses what changed in the AI's output.

## Files

| File | Description |
|---|---|
| [toolkit.pdf](toolkit.pdf) | 21 pages: 15 tasks (weak vs. improved prompt, analysis), failure log and limitations |
| [usage-guide.pdf](usage-guide.pdf) | One-page guide on how to pick and adapt a prompt, with a quick-reference table |

## Tasks covered

Secure login code, debugging a production bug, refactoring messy code, writing test cases, database schema design, docstrings, performance troubleshooting, debugging, reprioritization, self-review of AI-generated code, cloud infrastructure guidance, code migration, input validation, explaining a technical decision to a non-technical stakeholder, and critiquing alternative solutions.

## Approach

1. Chose the profession (Backend Developer) and derived the tasks from a real job description
2. For each task, wrote a weak prompt and an improved prompt and compared the outputs
3. Documented what the improved prompt changed, and when a broad prompt is still useful
4. Ran five extra prompts designed to expose where the AI fails (failure log)

## What the failure log found

- Numeric constraints are often missed without warning (a 20-character column came out 21 characters wide; a 350-word text was 388 words but reported as 350)
- The model can reverse a correct answer when challenged, even if there was no bug
- "Random" test data repeated names and cities
- Generated labels and mappings need manual cross-checking

Generated output involving numbers, counts or references should always be verified by hand.

## Author

Zara Naseer · The Sky Gen AI Internship Program · Submitted 20 Sept 2026
