# Student Performance Monitoring Dataset Examples

## Example 1

### Input (X)

```json
{
  "attendance": 95,
  "assignment_average": 92,
  "quiz_average": 90,
  "study_hours": 15,
  "participation": 9,
  "gpa": 3.9
}
```

### Output (y)

```json
{
  "predicted_grade": "A",
  "risk_level": "Low",
  "recommendation": "Maintain current study strategy."
}
```

---

## Example 2

### Input (X)

```json
{
  "attendance": 88,
  "assignment_average": 84,
  "quiz_average": 81,
  "study_hours": 12,
  "participation": 8,
  "gpa": 3.5
}
```

### Output (y)

```json
{
  "predicted_grade": "B",
  "risk_level": "Low",
  "recommendation": "Continue regular study schedule."
}
```

---

## Example 3

### Input (X)

```json
{
  "attendance": 80,
  "assignment_average": 75,
  "quiz_average": 72,
  "study_hours": 8,
  "participation": 6,
  "gpa": 3.0
}
```

### Output (y)

```json
{
  "predicted_grade": "B",
  "risk_level": "Medium",
  "recommendation": "Increase participation and revision time."
}
```

---

## Example 4

### Input (X)

```json
{
  "attendance": 72,
  "assignment_average": 70,
  "quiz_average": 68,
  "study_hours": 7,
  "participation": 5,
  "gpa": 2.8
}
```

### Output (y)

```json
{
  "predicted_grade": "C",
  "risk_level": "Medium",
  "recommendation": "Study at least 3 additional hours per week."
}
```

---

## Example 5

### Input (X)

```json
{
  "attendance": 65,
  "assignment_average": 62,
  "quiz_average": 60,
  "study_hours": 5,
  "participation": 4,
  "gpa": 2.5
}
```

### Output (y)

```json
{
  "predicted_grade": "C",
  "risk_level": "Medium",
  "recommendation": "Seek academic support from tutors."
}
```

---

## Example 6

### Input (X)

```json
{
  "attendance": 55,
  "assignment_average": 50,
  "quiz_average": 48,
  "study_hours": 3,
  "participation": 2,
  "gpa": 2.0
}
```

### Output (y)
