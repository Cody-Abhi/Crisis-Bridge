# CrisisSync — AI-Assisted Hotel Emergency Coordination

CrisisSync is a hospitality emergency-response product concept documented in this repository. It focuses on connecting hotel guests, responders and administrators through a coordinated SOS workflow, with an AI assistant to help administrators understand live hotel context and make faster operational decisions.

## The problem

During a hotel emergency, reporting and dispatch can depend on phone calls, radios and manual coordination. This creates delays and makes it difficult for administrators to see which incidents are active, which staff are available and what action is needed next.

## Proposed solution

CrisisSync is designed around three connected experiences:

- **Guest experience:** a simple SOS flow, emergency category selection, status updates and safety guidance.
- **Responder experience:** incident notifications, room/location details and response coordination.
- **Admin command centre:** a live overview of emergencies, staff availability, incident history and operational status.

## AI assistant concept

The Admin AI Assistant specification describes a Gemini-powered assistant that receives current hotel context before generating a response. Context may include active incidents, room details, assigned staff, on-duty status, pending approvals and response statistics.

The assistant is intended to provide concise, actionable support—not replace trained responders or official emergency services.

## Documentation in this repository

- `CrisisSync_AdminAI_PRD.md` — detailed requirements for the administrator AI assistant
- `CrisisSync_AdminAI_PRD.pdf` — PDF version of the admin assistant specification
- `CrisisSync_PRD.pdf` — core product requirements
- `CrisisSync_WalkieTalkie_PRD.pdf` — walkie-talkie/communication feature requirements

## Important status note

This repository currently contains product requirements and planning documents. Treat the documents as specifications, not as evidence that all proposed features are implemented or deployed. Check the implementation repository and its current source before relying on any capability.

## Safety

Crisis coordination software is safety-critical. Any real deployment requires security review, access controls, reliable notification delivery, operational testing, fallback procedures and validation with qualified emergency-response stakeholders. It must not replace local emergency services.

## Contributing

When adding a feature proposal, include its user problem, expected workflow, data requirements, failure cases, privacy/security considerations and acceptance criteria.
