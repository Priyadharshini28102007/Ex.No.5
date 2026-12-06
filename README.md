## EXP 5 – COMPARING PROMPTING TECHNIQUES THROUGH ENGINEERING PROBLEM-SOLVING SCENARIOS

### DATE: 6/12/26
### REGISTER NUMBER: 212225040318

## Aim:To compare different prompting techniques and evaluate their effectiveness in solving real-world engineering problems by using a problem selected from a student's 3rd-year or final-year project work.

## 1. PROJECT TITLE

**IoT-Based Smart Manufacturing and Predictive Maintenance System**

## 2. PROBLEM STATEMENT

In manufacturing industries, machines sometimes stop working unexpectedly due to technical problems. This causes production delays, increases maintenance costs and reduces efficiency.

To solve this problem, an IoT-based monitoring system can be developed using sensors and embedded controllers. It monitors machine conditions, detects abnormal changes and helps predict machine failures before they happen.

## 3. SELECTED ENGINEERING SCENARIO

A manufacturing company wants to develop a smart monitoring system to reduce machine failures.

The system should:
- Monitor machine temperature and vibration.
- Collect real-time machine data.
- Detect abnormal machine conditions.
- Predict possible machine failures.
- Reduce machine downtime and maintenance costs.

## 4. BASE PROMPT (NAÏVE PROMPT)

"Create an IoT-based machine monitoring system to detect machine failures."

**Expected Output:**

The AI suggests using IoT sensors, microcontrollers and monitoring software to detect machine problems.

## 5. DIFFERENT PROMPTING TECHNIQUES

### Technique 1 – Straightforward Prompt

**Prompt:**

"Explain how to develop an IoT-based machine monitoring system using temperature and vibration sensors. Describe the hardware, software and working process in simple English."

**Expected Output:**

The AI explains the required sensors, microcontroller, data collection and monitoring process.

### Technique 2 – Zero-shot Prompting

**Prompt:**

"Design an IoT-based predictive maintenance system for a manufacturing industry. Explain how the system monitors machine conditions and detects possible failures without giving any examples."

**Expected Output:**

The AI provides a direct solution without requiring examples.

### Technique 3 – Few-shot Prompting

**Prompt:**

"Identify machine problems and suggest IoT solutions.

Example 1:
Problem: High temperature.
Solution: Use a temperature sensor.

Example 2:
Problem: Excessive vibration.
Solution: Use a vibration sensor.

Now solve this problem:

Problem: Unexpected machine failure.
Suggest a suitable IoT-based solution."

**Expected Output:**

The AI suggests continuously monitoring sensor data and using predictive maintenance to identify possible machine failures.

### Technique 4 – Persona Pattern

**Prompt:**

"Act as an experienced IoT engineer. Design a smart machine monitoring system for a manufacturing company. Suggest suitable sensors, microcontrollers, software tools and methods to detect machine failures. Explain the implementation process."

**Expected Output:**

The AI provides a technical solution from an IoT engineer's perspective.

### Technique 5 – Step-by-Step Prompting

**Prompt:**

"Explain step by step how to develop an IoT-based predictive maintenance system. Include sensor selection, hardware connection, data collection, data analysis, failure detection and final implementation."

**Expected Output:**

The AI provides an organized implementation procedure from selecting sensors to testing the complete system.

## 6. AI TOOLS USED

1. ChatGPT
2. Google Gemini
3. Claude

## 7. COMPARISON OF NAÏVE AND IMPROVED PROMPTS

| Criteria | Naïve Prompt | Improved Prompt |
|---|---|---|
| Quality | Basic answer | Detailed answer |
| Accuracy | General information | More specific information |
| Depth | Limited explanation | Step-by-step explanation |
| Clarity | Less structured | Well-organized |
| Usefulness | General suggestions | Practical implementation ideas |

## 8. EVALUATION TABLE

The following is an illustrative evaluation based on a 5-point scale.

| Evaluation Criteria | Naïve Prompt | Improved Prompt |
|---|---:|---:|
| Relevance | 3 | 5 |
| Accuracy | 3 | 4 |
| Completeness | 2 | 5 |
| Clarity | 3 | 5 |
| Feasibility | 3 | 5 |
| Usefulness | 2 | 5 |
| **Total** | **16/30** | **29/30** |

## 9. ANALYSIS AND OBSERVATIONS

1. Naïve prompts provide only basic information about the engineering problem.
2. Improved prompts provide more detailed and structured answers.
3. Persona prompting gives suggestions from a professional point of view.
4. Few-shot prompting helps the AI understand the expected answer format.
5. Step-by-step prompting makes the implementation process easier to understand.
6. Clear prompts improve the relevance and usefulness of AI-generated responses.

## 10. FINAL SELECTED PROMPTING TECHNIQUE

**Selected Technique: Persona Pattern with Step-by-Step Prompting**

This technique is selected because it provides practical suggestions from an engineer's perspective and explains the implementation process clearly.

## 11. REFINED / FINAL PROMPT

"Act as an experienced IoT engineer. Design an IoT-based predictive maintenance system for a manufacturing company. Explain the complete implementation step by step, including temperature and vibration sensors, microcontrollers, data collection, cloud monitoring, failure detection and maintenance alerts. Suggest suitable technologies and explain how the system can reduce machine downtime and improve production efficiency. Present the answer in simple English."

## 12. ENGINEERING VALIDATION

The proposed system can be tested using temperature and vibration sensors connected to a microcontroller.

1. Connect the sensors to the microcontroller.
2. Collect machine temperature and vibration readings.
3. Send the collected data to a monitoring platform.
4. Identify abnormal readings using suitable threshold values.
5. Generate alerts when abnormal conditions are detected.
6. Test whether the system identifies faults and provides timely alerts.

The actual system performance should be verified through hardware testing and measured results.

## 13. CONCLUSION

Thus, different prompting techniques were applied to the selected engineering problem. The responses generated using naïve and improved prompts were compared based on quality, accuracy, completeness, clarity, feasibility and usefulness. The experiment shows that clear and well-structured prompts can produce more useful AI-generated solutions for engineering problems.

## RESULT: The prompt for the above said problem executed successfully
