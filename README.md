# Invoice Processing Manager

A multi-agent invoice-processing workflow built on Lyzr Studio. This project demonstrates how a manager agent can coordinate specialist agents to extract invoice fields, validate them against policy guidance, and format the final result into a clean, structured response.

## Overview

This workflow was built as a practical enterprise AI demo for a common business use case: invoice intake and preprocessing.

The system uses a manager agent plus three specialist sub-agents:

- **Invoice Extraction Agent** — extracts key invoice data fields
- **Invoice Validation Agent** — validates extracted data and flags issues
- **Invoice Formatting Agent** — returns a final clean structured output

## Why This Use Case

Invoice processing is a strong enterprise workflow example because it has:

- clear business value
- repetitive manual review steps
- structured outputs needed downstream
- opportunities for validation, memory, and policy grounding

## Architecture

### Manager Agent
**Invoice Processing Manager**
- Coordinates the full workflow
- Sends invoice content to the extraction agent
- Sends extracted fields to the validation agent
- Sends extracted fields plus validation notes to the formatting agent
- Returns one final response

### Sub-Agents

#### 1. Invoice Extraction Agent
Responsible for extracting:
- invoice number
- vendor name
- invoice date
- due date
- currency
- total amount
- tax amount
- line items

Rules:
- do not guess missing values
- clearly mark missing fields

#### 2. Invoice Validation Agent
Responsible for checking:
- missing fields
- invalid dates
- inconsistent totals
- suspicious values

This agent is grounded with a knowledge base:

- **Knowledge Base:** `invoice_validation_policies`
- **Mode:** RAG
- **Chunks:** 3
- **Retrieval Type:** Basic
- **Score Threshold:** 0.0

#### 3. Invoice Formatting Agent
Responsible for producing the final response in exactly three sections:

1. Extracted Invoice Fields
2. Validation Findings
3. Final Structured Output

Rules:
- concise and easy to read
- short bullet points
- no extra commentary
- no optional next steps unless explicitly requested

## Memory

Memory is enabled on the **manager agent**:
- **Provider:** Lyzr Cognis
- **Cross-session memory:** disabled

This allows the workflow to answer follow-up questions within the same session, such as asking what fields were missing from the previously processed invoice.

## Example Workflow

### Input
A user provides invoice text or invoice-like content.

### Flow
1. Manager receives the request
2. Extraction agent extracts invoice fields
3. Validation agent reviews extracted data using policy-grounded validation
4. Formatting agent produces final clean output
5. Manager returns final result

### Output
The final output contains:
- extracted invoice fields
- validation findings
- final structured output

## Example Scenarios Tested

### Scenario 1 — Missing Fields Handling
Tested invoices with missing due date, tax, subtotal, or other fields.

Expected behavior:
- missing values are flagged clearly
- no missing values are invented

### Scenario 2 — Memory Follow-Up
After processing an invoice, a follow-up prompt asked:
> What fields were missing or incomplete in that invoice?

Expected behavior:
- the manager remembers the recent invoice context within the same session

### Scenario 3 — RAG-Based Validation
Tested invoice data with:
- due date earlier than invoice date
- missing tax amount

Expected behavior:
- validation agent flags logical date issue
- validation agent flags missing tax information
- findings are grounded by policy rules from the KB

## Files

- `agent.yaml` — main packaged agent definition
- `SOUL.md` — purpose, behavior, boundaries, and response contract
- `README.md` — project overview and architecture

## Notes

This repository represents the packaged definition of the workflow based on the Lyzr Studio configuration, including:
- manager orchestration
- sub-agent roles and responsibilities
- manager memory configuration
- validation knowledge-base configuration

## Future Improvements

Possible next enhancements:
- file-based invoice input
- JSON structured output enforcement
- human-in-the-loop approval for flagged invoices
- ERP or accounts-payable integration
- invoice status tracking and audit logging

## Demo Positioning

This demo is designed to show:
- practical multi-agent orchestration
- memory-enabled follow-up handling
- RAG-grounded validation
- business-facing AI workflow design on Lyzr

It is intentionally simple, clear, and easy to explain in a live demo setting.
