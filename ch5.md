# Chapter 5: Software Quality and Testing

Quality does not happen by accident. It requires intentional effort throughout development. Software quality assurance (SQA) encompasses all activities that ensure software meets its requirements and is fit for purpose.

## Software Quality Assurance Metrics

Metrics tell us whether software is ready to deploy. Useful metrics include:

**Defect metrics:**
- Defect density - defects per thousand lines of code
- Defect arrival rate - new defects found per time period
- Defect resolution time - how long to fix defects
- Defect severity distribution - breakdown by severity level

**Coverage metrics:**
- Code coverage - percentage of code exercised by tests
- Requirements coverage - percentage of requirements with test cases
- Risk coverage - percentage of high-risk areas tested

**Process metrics:**
- Test pass rate - percentage of tests passing
- Build success rate - percentage of builds completing successfully
- Mean time between failures - reliability indicator

No single metric tells the whole story. High code coverage with failing tests is worse than lower coverage with passing tests. Metrics guide decisions but do not replace judgment.

## Defect Density and Corrective Actions

Defect density measures quality but also guides improvement. High defect density in a module signals problems. Perhaps the requirements were unclear. Maybe the code is too complex. Possibly the developer needs support.

Corrective actions include:
- **Root cause analysis** - understanding why defects occur
- **Process improvement** - changing how work happens to prevent recurrence
- **Refactoring** - restructuring problematic code
- **Training** - building skills where gaps exist
- **Reviews** - adding inspection steps for high-risk areas

The goal is not zero defects - that is impossible - but rather managing defect risk appropriately for the context.

## Factors Influencing Maintainability

Maintainable software is easier and cheaper to change. Factors include:

**Code quality:**
- Complexity - simple code is easier to understand
- Coupling - loose coupling limits change impact
- Cohesion - focused modules are easier to modify
- Documentation - clear explanations of intent

**Test coverage:**
- Comprehensive tests enable safe refactoring
- Well-designed tests serve as documentation
- Automated tests catch regressions immediately

**Architecture:**
- Clear boundaries between components
- Consistent patterns throughout the system
- Appropriate abstractions that hide complexity

**Knowledge management:**
- Documentation that stays current
- Code comments explaining why, not what
- Team knowledge sharing practices

## Security Patching and Vulnerability Management

Security is a quality dimension with special urgency. Vulnerabilities expose organizations to risk. Managing them requires:

**Vulnerability discovery:**
- Automated scanning tools
- Penetration testing
- Bug bounty programs
- Dependency monitoring

**Patch management:**
- Severity classification (critical, high, medium, low)
- Patch timeline based on severity
- Testing patches before deployment
- Emergency patching procedures for critical issues

**Technical debt in security:**
- Outdated dependencies with known vulnerabilities
- Legacy authentication mechanisms
- Insecure configurations
- Insufficient logging and monitoring

Security patching competes with feature development for resources. Organizations must balance responsiveness to threats with stability needs. The cost of ignoring security patches grows over time as attackers develop exploits.

## Key Takeaways

SQA metrics inform deployment decisions but require interpretation. Defect density guides improvement efforts. Maintainability depends on code quality, test coverage, architecture, and knowledge management. Security patching requires structured processes to manage vulnerabilities without destabilizing systems.
