# Chapter 6: Software Project Management

Software projects fail for many reasons. Requirements change. Estimates are wrong. Key people leave. Tools do not work as expected. Good project management anticipates problems and navigates around them.

## Communication Strategies

Software development is communication-intensive. Developers talk to each other about technical decisions. They talk to product managers about requirements. They talk to testers about quality. They talk to customers about needs.

Effective team communication:
- **Daily standups** - quick synchronization on progress and blockers
- **Sprint planning** - agreeing on what to build next
- **Retrospectives** - reflecting on what worked and what did not
- **One-on-ones** - building relationships and surfacing issues
- **Documentation** - capturing decisions for future reference

Communication problems manifest as:
- Requirements misunderstood
- Technical decisions made without consulting stakeholders
- Blockers hidden until they become crises
- Decisions forgotten and rehashed repeatedly

Good project managers create communication structures that fit the team. Some teams need more meetings. Others need more documentation. There is no universal best practice, only practices that work for specific contexts.

## Common Project Management Challenges

**Scope creep** - requirements expand beyond the original plan. Customers ask for "just one more thing." Managers add requirements without removing others. Scope creep is natural because understanding improves during projects. Managing it requires explicit change control processes.

**Estimation error** - developers underestimate complexity. Optimism bias leads to unrealistic schedules. Uncertainty makes precise estimates impossible. Good estimation uses ranges, historical data, and regular recalibration.

**Technical debt** - shortcuts taken to meet deadlines accumulate. The code becomes harder to change. Velocity slows. Addressing debt requires explicit allocation of time for refactoring.

**Staff turnover** - key people leave mid-project. Knowledge walks out the door. Replacements take time to ramp up. Mitigation includes knowledge sharing, documentation, and avoiding single points of failure.

**Integration problems** - components that worked separately fail when combined. Integration is always harder than expected. Continuous integration practices catch these problems early.

## Team Coordination

Coordination mechanisms keep teams aligned:

**Shared goals** - everyone understanding what success looks like
**Clear priorities** - knowing what matters most when tradeoffs are needed
**Defined interfaces** - agreements about how components interact
**Regular synchronization** - frequent touchpoints to maintain alignment

Large projects need more structure. Small projects can coordinate informally. The right amount of coordination depends on team size, project complexity, and organizational culture.

## Minimizing Downtime During Maintenance

Software maintenance sometimes requires downtime. Upgrading databases, deploying new versions, or reconfiguring infrastructure can interrupt service. Minimizing this downtime matters for user satisfaction and business operations.

Strategies include:

**Blue-green deployment** - running two identical production environments. Deploy to the inactive environment, test, then switch traffic. Rollback is instant if problems occur.

**Canary releases** - deploying to a small subset of users first. Monitoring for problems before full rollout. Limits blast radius of defective deployments.

**Database migrations** - backward-compatible schema changes that support both old and new code versions. This enables zero-downtime deployments.

**Feature flags** - code changes deployed but disabled. Flags enable gradual rollout and instant rollback without redeployment.

**Scheduled maintenance windows** - when downtime is unavoidable, planning it for low-usage periods with advance notice to users.

## Key Takeaways

Project management requires deliberate communication structures. Common challenges include scope creep, estimation error, technical debt, and staff turnover. Team coordination needs appropriate mechanisms for the context. Maintenance downtime can be minimized through deployment strategies like blue-green deployment, canary releases, and feature flags.
