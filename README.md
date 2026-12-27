# Bibi Visa & Document Centre — Service Operations Architecture Brief

> A structured intake and appointment workflow for a document-support business, designed to reduce rework while keeping staff responsible for final review.

## Status

**Operating-readiness / soft-launch stage.** The intake backend and calendar workflow are operational; the physical service is being prepared for controlled launch.

## The problem

Document-support services involve sensitive personal information, changing requirements, appointment coordination, and high consequences for incomplete submissions. An open-ended chat or generic form creates avoidable rework.

## Product approach

- Collect the service type and essential client details through guided intake.
- Explain what information is needed without presenting the system as a government authority.
- Route each case to a structured staff review.
- Coordinate appointments through calendar availability.
- Keep final document and eligibility decisions with trained staff and the relevant authority.

## High-level architecture

```mermaid
flowchart LR
    A[Client enquiry] --> B[Guided intake]
    B --> C[Case record]
    C --> D[Document checklist]
    D --> E[Staff review]
    E --> F{Ready?}
    F -->|Needs information| G[Follow-up request]
    F -->|Ready| H[Appointment scheduling]
    H --> I[Service delivery]
```

## My role

I designed the service blueprint, intake logic, appointment workflow, operating-readiness plan, and the boundaries between automation, administrative support, and human review.

## Key decisions and trade-offs

### Structured intake before appointment

Capturing the right information early reduces avoidable visits and lets staff prepare. The form remains concise enough that clients who prefer to talk can still complete only the essentials.

### Human review remains mandatory

Automation can organize information and generate checklists, but staff retain responsibility for interpreting requirements and checking documents.

### Privacy by design

The public workflow avoids exposing case information. Sensitive documents and identity data are kept out of public repositories and architecture materials.

### Launch capacity deliberately

Soft-launch limits allow the team to test the full client journey, identify bottlenecks, and refine procedures before accepting higher volume.

## What changed during development

- The initial concept evolved into a service-operations system rather than a generic chatbot.
- Calendar coordination became part of the workflow instead of a manual afterthought.
- Launch planning added hardware, document handling, backup, and rehearsal requirements alongside software readiness.

## What this proves

- Service design across software and physical operations.
- Human-in-the-loop workflow design for sensitive information.
- Ability to translate a working backend into an operational launch plan.

## Technology categories

Responsive intake application, managed backend services, calendar integration, structured case records, and notification workflows.

## What this brief intentionally omits

This repository contains no source code, credentials, client data, identity documents, endpoints, database schema, internal checklists, staff procedures, or deployment details.

## About

Designed and built by **Jamal Gilbert** through **Schejoule**.

[Portfolio](https://jamal-gilbert-portfolio.lovable.app) · [LinkedIn](https://linkedin.com/in/jamalgilbertgy) · [jgilbert@schejoule.com](mailto:jgilbert@schejoule.com)
