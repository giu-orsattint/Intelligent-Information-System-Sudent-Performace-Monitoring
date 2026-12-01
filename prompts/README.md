# Lab 1.4

# /prompts/ – AI Agent Prompts

This directory documents how the proposed thesis system is used as an end-to-end solution implemented by a single AI agent.

---

# The System as One Agent

The Intelligent Student Performance Monitoring Agent operates as a complete AI system.

- Input X: student academic and behavioral data.
- Output y: predicted academic performance, risk level, and personalized recommendations.

The agent uses supervised learning examples from `/data/student_performance_examples.csv`.

---

# Input Variables (X)

- Attendance Rate
- Assignment Average
- Quiz Average
- Study Hours per Week
- Participation Score
- GPA

---

# Output Variables (y)

- Predicted Grade
- Risk Level
- Personalized Recommendation

---

# Pipeline Stages Handled by the Agent

| Stage | What the Agent Does |
|---------|--------------------|
| 1. Data Understanding | Reads and validates student information |
| 2. Inference | Identifies patterns in attendance, grades, participation, and study habits |
| 3. Reasoning | Evaluates academic performance and estimates risk level |
| 4. Output Generation | Produces predicted grade, risk assessment, and recommendations |

---

# Example Decision Logic

Students with:

- High attendance
- High assignment and quiz scores
- Strong participation
- High GPA

are typically classified as:

```text
Predicted Grade: A/B
Risk Level: Low
```

Students with:

- Low attendance
- Low academic results
- Low participation

are typically classified as:

```text
Predicted Grade: D/F
Risk Level: High
```

---

# Files

| File | Content |
|--------|--------|
| prompt_1_zero_shot.md | One new observation X without examples |
| prompt_2_few_shot.md | Same task with known (X,y) examples from the dataset |
| README.md | This file |

---

# How to Use

1. Copy the prompt into an LLM (Gemini, ChatGPT, Claude, Copilot, etc.).
2. Provide a student observation as input X.
3. The AI agent performs:
   - Data Understanding
   - Reasoning
   - Performance Prediction
   - Recommendation Generation
4. Read the generated output y.
5. Compare the zero-shot and few-shot responses for the same observation.
