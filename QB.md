# Question Bank: CMT 311 Fundamentals of Software Engineering

Open-ended questions to help prepare for exams.

---

## Chapter 1: Introduction to Software Engineering

1. **Maintenance vs. Development**: Explain why software maintenance typically consumes 60-80% of a system's total lifecycle cost. Describe the four types of maintenance (corrective, adaptive, perfective, and preventive) and provide a real-world example for each.

2. **Professional Responsibility**: A software engineer discovers that their employer is collecting user data beyond what was disclosed in the privacy policy. They also find that this data is being sold to third parties without user consent. Using the principles of software engineering ethics, analyze what professional responsibilities the engineer has in this situation and what courses of action might be appropriate.

3. **Regression Testing**: Your team is about to release a critical security patch for a banking application. Explain what regression testing is, why it is essential in this scenario, and what specific risks you would be trying to mitigate through comprehensive regression testing.

---

## Chapter 2: Software Requirements Engineering

4. **Requirements Types**: A client asks you to build an e-commerce platform. They mention wanting "fast checkout" and "secure payments." Analyze these requirements: identify whether each is functional or non-functional, explain the ambiguity in these statements, and describe what specific questions you would ask to refine them into testable requirements.

5. **Conflict Resolution**: The marketing team wants a feature released in two weeks to beat a competitor. The security team insists on additional authentication steps that would delay release by a month. The UX team believes the current design is too complex and needs simplification. As the requirements engineer facilitating this discussion, describe how you would approach resolving these conflicting stakeholder demands.

6. **Elicitation Techniques**: Your team is building software for hospital nurses to manage patient medications. The current system is paper-based and has been used for 20 years. Compare and contrast at least three different elicitation techniques you might use in this scenario, explaining the advantages and limitations of each for this specific context.

---

## Chapter 3: Software Design and Architecture

7. **Coupling and Cohesion**: You are reviewing a codebase where one module is responsible for user authentication, sending emails, calculating taxes, and generating PDF reports. Analyze this design using the concepts of coupling and cohesion. What specific problems might this cause, and how would you refactor it to improve the design?

8. **Monolith to Microservices**: A successful startup has grown from 5 to 50 developers. Their monolithic application has become difficult to deploy and scale. The CTO wants to migrate to a microservices architecture. Describe an incremental migration strategy that minimizes risk, explaining the specific steps you would take and the potential pitfalls to avoid.

9. **Programming Standards**: Your team of 12 developers has no coding standards. Code reviews are taking longer than expected because each file uses different naming conventions and formatting styles. Design a practical approach to introducing and enforcing programming standards without disrupting current development velocity.

---

## Chapter 4: Software Development Process Models

10. **Process Model Selection**: Compare and contrast when you would choose Waterfall versus Agile development approaches. Provide specific scenarios where each would be appropriate and explain what factors would make you choose one over the other.

11. **Distributed Teams**: Your company is opening a development office in a timezone 12 hours different from headquarters. Describe the specific collaboration and integration strategies you would implement to ensure both teams can work effectively together. Address communication, code integration, and knowledge sharing.

12. **Startup Context**: A startup founder wants to build a minimum viable product (MVP) in three months with a team of four developers. They are debating between Scrum and Kanban. Analyze the tradeoffs of each approach for this specific context and provide a recommendation with justification.

---

## Chapter 5: Software Quality and Testing

13. **Quality Metrics**: Your team is preparing for a major product launch. Management wants to know if the software is "ready." Describe at least four different quality metrics you would use to assess deployment readiness, explaining what each metric tells you and what limitations each has.

14. **Defect Management**: Analysis shows that one particular module has significantly higher defect density than the rest of the codebase. Walk through the process you would use to determine the root cause and describe the corrective actions you might take based on different potential root causes.

15. **Security Patching**: A critical vulnerability has been discovered in a third-party library your application depends on. The patch is available but requires upgrading to a new major version that has breaking API changes. Describe how you would approach this situation, balancing security urgency with system stability.

---

## Chapter 6: Software Project Management

16. **Scope Creep**: Six months into a year-long project, stakeholders have requested 30% more features while keeping the original deadline. The development team is already working at capacity. Analyze this situation and propose specific strategies for managing scope creep while maintaining stakeholder relationships.

17. **Technical Debt**: During a sprint retrospective, the team identifies that they have accumulated significant technical debt due to shortcuts taken to meet previous deadlines. The product owner wants to focus entirely on new features. As the technical lead, how would you make the case for addressing technical debt, and what specific proposal would you make about how to balance debt reduction with feature development?

18. **Zero-Downtime Deployment**: Your e-commerce platform processes $1 million in transactions daily. You need to deploy a major database schema change. Describe at least two strategies for minimizing or eliminating downtime during this deployment, explaining the technical approach and any tradeoffs involved.

---

## Integration Questions

19. **Cross-Chapter Analysis**: A software project has failed - it is six months behind schedule, 50% over budget, and the delivered software does not meet user needs. Using concepts from multiple chapters, analyze what might have gone wrong at each phase (requirements, design, process selection, quality assurance, and project management) and what preventive measures could have been taken.

20. **Ethical and Practical Tradeoffs**: You are leading a project for a healthcare application that will store sensitive patient data. The deadline is tight, and the client is pushing to skip certain security reviews to save time. Using ethical principles from Chapter 1 and quality concepts from Chapter 5, analyze this situation. What is your recommendation, and how would you communicate it to the client?
