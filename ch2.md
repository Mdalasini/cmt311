# Chapter 2: Software Requirements Engineering

Requirements engineering is where projects succeed or fail. Studies consistently show that requirement errors are the most expensive to fix later. Getting requirements right at the start saves time, money, and frustration.

## Functional vs. Non-Functional Requirements

**Functional requirements** describe what the system should do. They specify behaviors, functions, and features. "The system shall allow users to reset passwords via email" is a functional requirement. These are often easier to identify because users directly request them.

**Non-functional requirements** describe how the system should behave. They constrain the solution rather than defining features. Examples include:
- Performance - response times under load
- Security - encryption standards and access controls
- Reliability - uptime percentages and fault tolerance
- Usability - learning time and error rates
- Maintainability - code complexity limits

Non-functional requirements are trickier. Users rarely ask for "99.99% uptime" directly. They say "the system needs to always work." Engineers must translate vague desires into measurable constraints.

## Requirements Elicitation

Elicitation means drawing out requirements from stakeholders. This is harder than it sounds. Users often do not know what they want until they see it. They describe symptoms rather than root problems. They assume context that engineers lack.

Common elicitation techniques include:
- **Interviews** - one-on-one conversations with stakeholders
- **Workshops** - group sessions to reach consensus
- **Observation** - watching users work with current systems
- **Prototyping** - building quick mockups to stimulate feedback
- **Questionnaires** - gathering information from many people
- **Document analysis** - studying existing system documentation

Vague requirements are normal at first. "Make it fast" or "user-friendly" or "secure" are starting points, not endpoints. Good engineers ask follow-up questions. How fast? Under what conditions? Compared to what baseline? For which users?

## Requirements Refinement

Raw requirements need refinement. The process moves from vague concepts to precise specifications. This involves:

1. **Clarification** - removing ambiguity
2. **Prioritization** - deciding what matters most
3. **Feasibility analysis** - checking what is technically possible
4. **Traceability** - linking requirements to design and test

User stories help bridge the gap. A story like "As a customer, I want to track my order so I know when it arrives" captures intent without prescribing implementation. Acceptance criteria add precision: "Given an order number, when I enter it in the tracking page, then I see current location and estimated delivery."

## Requirements Validation

Validation checks that requirements are correct and complete. Techniques include:
- **Reviews** - stakeholders examining requirements documents
- **Prototyping** - demonstrating functionality early
- **Test case generation** - if you cannot write a test, the requirement is unclear
- **Model validation** - checking formal models against reality

Conflicts happen. Marketing wants features fast. Security wants more validation steps. Users want simplicity. Engineers want maintainability. Requirements engineering involves negotiating these conflicts and finding acceptable compromises.

## Evaluating Technology Suitability

During elicitation, engineers must evaluate whether proposed solutions are feasible. This involves assessing:
- Technical maturity - is the technology proven or experimental?
- Team expertise - can the team work with this technology?
- Integration complexity - how hard to connect with existing systems?
- Long-term viability - will this technology be supported in five years?

Premature technology choices constrain requirements. Agile approaches delay technical decisions until enough is known. This keeps options open and reduces the risk of backing into a corner.

## Key Takeaways

Functional requirements describe what systems do; non-functional requirements constrain how they do it. Elicitation requires active techniques to draw out unstated needs. Refinement transforms vague ideas into testable specifications. Validation catches errors early when they are cheap to fix. Technology evaluation during elicitation prevents unrealistic requirements.
