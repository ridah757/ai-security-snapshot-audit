# Enterprise AI Security Snapshot Audit

**Name:** Hassan Rida  
**Course:** ITAI 1370  
**Date:** December 3, 2026

## Executive Summary

This audit examines the security risks of an AI Customer Support Assistant. The system uses a Large Language Model (LLM) to answer customer questions. Its main purpose is to provide fast and accurate customer support while protecting sensitive information.

The overall risk rating is Moderate. Prompt injection is the highest identified security risk.

## System Overview

The AI assistant uses the following data sources:

- Company FAQ Database
- Product Catalog
- Customer Questions

The system helps reduce customer waiting times, improve customer service, and reduce employee workload.

## Threat Matrix

| Threat | Risk Level | Potential Impact |
|---|---|---|
| Prompt Injection | High | Manipulation of AI responses |
| Data Disclosure | Medium | Exposure of sensitive information |
| Data Poisoning | Medium | Incorrect or misleading responses |
| Service Disruption | Low | Temporary loss of service |

## Security Risk Dashboard

| Category | Risk Rating |
|---|---|
| Overall Risk | Moderate |
| Confidentiality | Medium |
| Integrity | Medium |
| Availability | Low |

## Security Controls

The following controls are recommended for the system:

- Input Validation: Filter suspicious and malicious customer inputs.
- Output Monitoring: Check AI responses for harmful or sensitive content.
- Access Control: Restrict access to authorized information.
- Audit Logging: Record system activity to identify security incidents.

## Audit Conclusion

The AI Customer Support Assistant can improve customer service, but it also introduces security risks. Prompt injection is the main concern because attackers may attempt to manipulate the system.

I recommend improving prompt filtering, expanding monitoring coverage, conducting regular security reviews, and strengthening governance documentation.

The final estimated risk rating is Moderate. This assessment is based on the provided hypothetical scenario rather than testing a deployed system.

## AI Use Disclosure

AI-assisted tools were used to support the development of this project. All outputs were reviewed, validated, and edited by the student prior to submission. The student accepts responsibility for the accuracy and completeness of the final deliverables.
