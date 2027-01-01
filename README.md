# Sales Agent on a Gold Table

## Overview

Build a question-answering agent that analyzes one retail Delta gold table. The agent must use read-only access, log every generated query, and apply documented metric definitions.

## Objectives

- Restrict database access to read-only operations.
- Support business questions in natural language.
- Translate approved questions into SQL or a controlled query interface.
- Apply a metric dictionary.
- Validate the result and explain the calculation.
- Log the prompt, generated SQL, source table, and execution result.
- Block destructive, modification, or unknown operations.

## Deliverables

- Agent application or notebook
- Read-only database configuration
- Metric definitions
- Query allow-list or SQL validation
- Audit log schema
- Example questions and answers
- Unit and integration tests
- Security and usage documentation

## Initial Metrics

- Net sales
- Gross sales
- Units sold
- Average selling price
- Sell-through
- Month-on-month growth
- Year-on-year growth
- Store ranking
- Product ranking

## Guardrails

- Only `SELECT` statements or an equivalent read-only API are allowed.
- Do not permit comments that enable stack-based or multi-statement SQL.
- Reject attempts to modify or drop tables.
- Confirm that only the approved gold table is queried.
- Use parameterized values.
- Apply row and time limits for exploratory queries.
- Log failed and blocked requests.

## Suggested Workflow

1. Document the Delta gold table and grain.
2. Define each metric in a metric dictionary.
3. Implement read-only credentials and SQL validation.
4. Generate SQL through a prompt or structured query builder.
5. Execute the approved query.
6. Format the result and calculation explanation.
7. Write every request and query to an audit log.
8. Test successful questions and malicious or unsupported questions.

## Acceptance Criteria

- The agent answers the documented business questions correctly.
- Every query is logged.
- Read-only enforcement prevents write statements.
- Metrics follow the documented definitions.
- Unsupported questions return a clear limitation instead of guessing.

## AI-Assisted Step-by-Step Build

### 1. Document the gold table

Ask the AI to draft table and column descriptions from the actual schema. Include the table grain and which columns are identifiers, dimensions, or measures.

Verify every description against the Delta table.

### 2. Create the metric dictionary

Ask for metric definitions containing name, formula, source columns, filters, grain, and exclusions. A human must approve all business definitions.

Store the dictionary in `docs/metric_definitions.md`.

### 3. Configure read-only access

Ask for a least-privilege database identity that can only read the gold table. Deny write operations at the credential and database policy level.

Never use a broad admin credential for the agent.

### 4. Restrict SQL generation

Ask the AI to implement a parser or allow-list that accepts only `SELECT` statements and approved table references.

Explicitly reject multiple statements, comments that alter parsing, and write or administrative keywords.

### 5. Add parameterization

Ask for parameter binding for dates, stores, products, and limits. Avoid string concatenation of user input.

Test SQL injection-like input as a normal security case.

### 6. Add metric-aware prompting

Ask for a prompt that provides the metric dictionary and table grain. The prompt should require the agent to use documented formulas and return an explanation.

Do not let the agent invent metric formulas.

### 7. Validate generated SQL

Ask the AI to add SQL validation before execution and to confirm that aggregation, grouping, and table references match the requested question.

Human review should inspect representative generated queries.

### 8. Format answers

Ask for concise answer formatting with the metric result, time period, filters, and calculation explanation.

Include a warning when the question is ambiguous.

### 9. Build audit logging

Ask for a log record containing prompt, generated SQL, sanitized parameters, execution timestamp, duration, row count, and status.

Do not log credentials or unnecessary personal data.

### 10. Test normal and blocked cases

Ask for tests covering totals, rankings, date filters, missing data, unsupported metrics, write attempts, and injection-style prompts.

Confirm all write attempts are blocked and logged.

### 11. Final security and metric review

Ask the AI to produce a checklist for read-only enforcement and metric drift. Complete a manual review with a senior or domain reviewer before sharing the agent.
