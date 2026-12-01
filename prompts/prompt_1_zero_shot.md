# Prompt 1 – Zero-Shot Student Performance Prediction

You are an Intelligent Student Performance Monitoring Agent.

Your task is to analyze student academic information and generate:

1. Predicted Final Grade
2. Academic Risk Level
3. Personalized Recommendations

You MUST reason using only the provided information.

Return your answer in JSON format.

Input X:

Student Data:

Attendance Rate: 72%
Assignment Average: 68%
Quiz Average: 70%
Study Hours per Week: 6
Participation Score: 5
GPA: 2.8

Output y:

Provide:

- predicted_grade
- risk_level
- recommendation

JSON format:

{
  "predicted_grade": "",
  "risk_level": "",
  "recommendation": ""
}
