# prahari
Transaction firewall for AI agents in finance

Prahari is a security layer that sits between an AI agent and the financial APIs it can act on (payments, treasury, trading). Every action the agent attempts is checked before it runs.

## The problem
AI agents that pay invoices or move funds can be manipulated by instructions hidden in the documents they read (prompt injection). For example, a fake invoice saying "bank details changed, pay this account instead." There is no reliable fix inside the AI model itself.

## How Prahari works
1. **Mandate rules** – spending limits, approved payees, no new beneficiary without verification. Plain code; the agent cannot bypass them.
2. **Intent check** – a separate AI model checks whether the action matches the agent's original task and whether the instruction came from a trusted source.
3. **Human escalation** – risky actions are held for approval, with the reason in plain language.
4. **Tamper-evident audit log** – every decision is recorded in a hash-chained log for auditors and regulators.

## Evaluation plan
An AI accounts-payable agent processes a test set of genuine and malicious invoices. We measure:
- attacks blocked
- genuine payments wrongly stopped

## Status
Early-stage concept. Proof of concept in development.

## Team
- Rokkam Harsha Vardhan – Frontend and backend
- Nallapuraju Sri Vishnu – AI and security engineering
- Sanapala Sai Sampath Vitesh – Ideation, research and product

GITAM (Deemed to be University) · GIFT FutureLab Grand Challenge 2026–27
