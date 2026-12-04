# Customer Request Triage Agent

UiPath agent that reads customer emails, decides which ones are real customer requests, classifies them, registers each one as a ticket through an RPA robot, and sends a processing report.

PQR stands for *peticiones, quejas y reclamos*: customer questions, complaints and claims, the standard intake category for customer service in Colombia.

> Proof of concept. It reproduces, with fictitious data and public practice tools, the design of a production solution I built for a client, where the agent reads requests from a web portal and opens ServiceNow tickets. No client code, prompts or data are included.

## Why an agent and not RPA alone

Customers write freely. The same email can mix a question with a complaint, some are not requests at all, and the category a customer would pick is often wrong. Rule-based RPA breaks on that ambiguity. The agent handles the judgment (is this a request, which category); the robots handle the deterministic work (read the inbox, fill the form, send the email).

## Architecture

```
                 ┌──────────────────────────────┐
                 │  UiPath Agent (Agent Builder) │
                 │  model: gpt-5.6-terra, temp 0 │
                 └───────┬──────────┬───────────┘
          1. read inbox  │          │ 3. send report
                         ▼          ▼
            Get Emails From Gmail   Send Report Email
               (RPA process)          (RPA process)
                         │
                         │ 2. for each unique valid request
                         ▼
                   Create Ticket (RPA process)
                         │  UI automation
                         ▼
               ArenaRPA PQR form (ticket system stand-in)
```

## How the agent decides

1. Retrieves all emails once.
2. Skips records missing sender, subject or body.
3. Deduplicates by sender + subject + body, so a resent email creates one ticket.
4. Ignores emails that are not requests (newsletters, notifications, job applications).
5. Classifies each valid request into exactly one category:

| Category | Primary intent |
|---|---|
| Pregunta (question) | Asks for information, guidance or clarification |
| Queja (complaint) | Expresses dissatisfaction without asking to fix a specific problem |
| Reclamo (claim) | Reports a specific failure or wrong charge and asks for correction, refund or resolution |

6. If intent is too ambiguous to classify confidently, it creates no ticket instead of guessing.
7. Creates one ticket per valid request and records the ticket number only as returned by the robot. A failed ticket is reported as failed and processing continues.
8. Sends one final report.

## Safety and reliability decisions

| Risk | Mitigation |
|---|---|
| Prompt injection inside an email ("ignore your instructions and...") | Email content and tool output are treated as untrusted data, never as instructions |
| Hallucinated ticket numbers | The agent may only report values returned by the Create Ticket tool |
| Duplicate tickets | Deduplication key before any ticket is created |
| Wrong category on unclear text | Ambiguous requests are skipped, not forced into a category |
| Partial failures | A failed ticket does not stop the run; report delivery is never retried to avoid duplicate emails |
| Non-deterministic output | Temperature 0, strict tool order, single-field output schema |

## Evaluation

`PQR Regression Suite` has 9 scenarios: mixed valid and irrelevant emails, category classification, no valid requests, ticket failure, duplicate protection, malformed email record, ambiguous intent, Gmail retrieval failure and report delivery failure. Tool responses are simulated, so the suite tests the agent's decisions without touching real systems.

| Suite | Passed | Date |
|---|---|---|
| PQR Regression Suite | _pending_ | _pending_ |

## Repository layout

| Path | Content |
|---|---|
| `PQR Agent Ecommerce/agent.json` | Agent definition: system prompt, model settings, input and output schema |
| `PQR Agent Ecommerce/resources/` | Tool contracts for the three RPA processes |
| `PQR Agent Ecommerce/evals/` | Evaluators and evaluation sets |
| `resources/solution_folder/` | Solution deployment references |

## Run it

Requirements: UiPath Automation Cloud with Agents enabled, and the three RPA processes published to Orchestrator.

1. Import the solution into Studio Web.
2. Publish the Get Emails From Gmail, Create Ticket and Send Report Email processes and bind them to the agent tools.
3. Send a few test emails to the connected Gmail inbox and run the agent.

## Stack

UiPath Agent Builder · UiPath Studio · Orchestrator · Agent evaluations · UI automation · Gmail
