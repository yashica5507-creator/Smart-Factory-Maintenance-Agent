# Smart-Factory-Maintenance-Agent
### AI-Powered Industrial Fault Detection and Predictive Maintenance System

An AI-powered multi-agent workflow built using **n8n and Google Gemini** to monitor industrial machine sensor readings, retrieve historical maintenance records, analyse potential faults, evaluate maintenance recommendations, and generate safety-reviewed maintenance decisions.

The system combines rule-based validation with AI-powered reasoning to support smarter and more reliable factory maintenance workflows.

---

## 📌 Project Overview

Industrial machines continuously generate sensor data such as temperature and vibration. Abnormal readings can indicate potential equipment problems and require timely maintenance.

The Smart Factory Maintenance Agent automates the initial maintenance decision-making process.

It receives machine sensor data through a webhook, validates the readings, retrieves historical maintenance information, and uses specialized AI agents to analyse and evaluate maintenance recommendations.

A Critic Agent reviews the Planner Agent's recommendation before the workflow produces its final maintenance decision.

## 🎯 Objectives

- Monitor industrial machine sensor readings.
- Validate incoming data using a Guardrail mechanism.
- Detect abnormal temperature and vibration readings.
- Retrieve historical machine maintenance records.
- Generate AI-powered maintenance recommendations.
- Evaluate recommendations using a separate Critic Agent.
- Track review attempts and support retry handling.
- Generate a final maintenance decision with safety status.

## 🏗️ System Architecture

```text
             Machine Sensor Data
                      |
                      v
                 Webhook
                      |
                      v
              Guardrail Validation
                      |
                      v
              Risk Assessment (IF)
                      |
                      v
             Machine History Retrieval
                      |
                      v
            Aggregate Machine History
                      |
                      v
             Gemini Maintenance Planner
                      |
                      v
                Maintenance Critic
                      |
                      v
                 Retry Counter
                      |
                      v
              Check Critic Decision
                      |
              +-------+-------+
              |               |
           Approved         Rejected
              |               |
              v               v
       Final Decision     Retry / Review
              |
              v
        Final JSON Output
```

## 🤖 AI Agents

### 1. Maintenance Planner Agent

Powered by Google Gemini.

Responsibilities:
- Analyse current sensor readings.
- Compare readings against configured limits.
- Examine historical maintenance records.
- Identify possible machine issues.
- Recommend appropriate maintenance actions.
- Assess the machine's risk level.

### 2. Maintenance Critic Agent

A separate AI Agent that reviews the Planner's recommendation.

Responsibilities:
- Verify whether the recommendation matches sensor readings.
- Check whether the risk classification is reasonable.
- Evaluate the maintenance recommendation.
- Identify unsupported conclusions.
- Return an approval or rejection decision.

Expected review fields:

| Field | Description |
|---|---|
| critic_status | APPROVED / REJECTED |
| safety_check | PASSED / FAILED |
| feedback | Review feedback |
| correction_required | Whether corrections are needed |
| reason | Explanation for the decision |

## ⚙️ Workflow Components

| Component | Purpose |
|---|---|
| Webhook | Receives machine sensor data |
| Code Node | Validates input and calculates risk |
| IF Node | Routes valid and invalid data |
| Edit Fields | Prepares machine information |
| Data Table | Stores maintenance history |
| Get Row(s) | Retrieves historical records |
| Aggregate Code Node | Combines historical information |
| Gemini AI Agent | Generates maintenance recommendations |
| Maintenance Critic | Evaluates the recommendation |
| Retry Counter | Tracks review attempts |
| IF Nodes | Checks approval and retry conditions |
| Final Maintenance Decision | Produces the final result |

## 🛠️ Technology Stack

| Technology | Usage |
|---|---|
| n8n | Workflow automation and orchestration |
| Google Gemini API | AI-powered reasoning |
| JavaScript | Guardrail validation and retry logic |
| n8n Data Tables | Maintenance history storage |
| Webhooks | Machine data ingestion |
| AI Agents | Maintenance planning and critical evaluation |

## 📥 Sample Input

The workflow receives machine data through a POST Webhook request.

```json
{
  "machine_id": "M101",
  "machine_name": "Industrial Motor",
  "temperature": 60,
  "vibration": 5,
  "temperature_limit": 80,
  "vibration_limit": 10,
  "production_status": "normal",
  "spare_part": "Motor Bearing"
}
```

## 🛡️ Guardrail and Risk Assessment

The Guardrail validates the incoming data before allowing it into the AI workflow.

Validation includes:

- Machine ID must be M101, M102, or M103.
- Temperature must be within the configured validation range.
- Vibration must be within the configured validation range.
- Sensor limits must be positive.
- Production status must be normal, warning, or critical.

### Demonstration risk classification

The prototype uses the maximum ratio of sensor reading to its configured limit.

| Utilization | Risk Level |
|---|---|
| Below 80% | LOW |
| 80% to below 100% | MEDIUM |
| 100% or above | HIGH |

These are demonstration thresholds, not certified industrial safety standards.

## 🧠 Maintenance History

The system uses an n8n Data Table named `Machine_Maintenance_History`.

Stored information includes:

- Machine ID
- Machine name
- Temperature
- Vibration
- Fault description
- Maintenance action
- Maintenance status
- Event timestamp

Historical records are retrieved and passed to the Maintenance Planner to provide additional context.

## 🔄 Critic Review and Retry Handling

The Critic Agent evaluates the maintenance plan.

- **APPROVED:** The recommendation passes the critic review.
- **REJECTED:** The recommendation requires correction or further review.

A Retry Counter tracks the review attempt and supports a configurable maximum of three attempts.

The workflow uses conditional routing to check the critic's decision and retry status.

## ✅ Successful Execution

### Test Scenario: Industrial Motor – M101

Input sensor readings:

| Parameter | Value |
|---|---:|
| Temperature | 60 |
| Temperature Limit | 80 |
| Vibration | 5 |
| Vibration Limit | 10 |
| Production Status | Normal |

### Critic Agent Result

```json
{
  "critic_status": "APPROVED",
  "safety_check": "PASSED",
  "correction_required": false
}
```

### Final Maintenance Decision

```json
{
  "machine_id": "M101",
  "final_decision": "MAINTENANCE PLAN APPROVED",
  "safety_status": "PASSED",
  "explanation": "Sensor readings confirm the machine is in a normal state. The maintenance planner has correctly assessed the risk level as LOW and has not recommended any invasive repairs or unauthorized shutdowns.",
  "next_action": "Human manager review before critical maintenance"
}
```

**Execution Result:** The Planner generated a recommendation, the Critic approved it, and the workflow successfully produced the final maintenance decision.

## 🚀 How to Run the Project

### Prerequisites

- n8n account (cloud or self-hosted)
- Google Gemini API key
- Basic understanding of n8n workflows
- Internet connection

### Setup Instructions

1. Create an account or log in to n8n.
2. Create a new workflow.
3. Add a Webhook node and configure it for POST requests.
4. Implement the Guardrail using a JavaScript Code node.
5. Configure the machine maintenance Data Table.
6. Add the history retrieval and aggregation nodes.
7. Configure the Gemini Maintenance Planner Agent.
8. Add the Maintenance Critic Agent and connect the Gemini Chat Model.
9. Configure retry tracking and conditional decision nodes.
10. Add the Final Maintenance Decision node.
11. Send test machine sensor data to the Webhook.
12. Execute the workflow and inspect the output.

**Note:** Configure your own Gemini API credentials in n8n. Do not expose API keys or webhook credentials in public repositories.

## 📸 Project Screenshots

Add your actual n8n screenshots in the repository using this structure:

```text
screenshots/
├── workflow-architecture.png
├── webhook-input.png
├── critic-approval.png
└── final-maintenance-decision.png
```

## 🔮 Future Enhancements

- Real-time IoT sensor integration.
- Live machine monitoring dashboard.
- Predictive failure detection using machine learning.
- Automated spare-part inventory checking.
- Human-in-the-loop approval integration.
- Notifications through email or messaging platforms.
- Advanced historical trend analysis.
- Integration with industrial IoT platforms.

## ⚠️ Disclaimer

This project is an educational prototype demonstrating AI-powered workflow automation. It is not a certified industrial monitoring or safety system.

All maintenance recommendations must be reviewed by qualified personnel before being applied to real industrial equipment. The AI agents must not independently authorize machine shutdowns or execute safety-critical operations.

## 👩‍💻 Author

**Yashika R**

B.Tech – Artificial Intelligence and Data Science

Interested in Artificial Intelligence, Machine Learning, Generative AI, and Agentic AI.

---

⭐ If you find this project interesting, consider giving the repository a star!

**Built with n8n + Google Gemini + JavaScript.**
