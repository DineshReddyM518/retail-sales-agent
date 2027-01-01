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
