# OctoAcme Personas

This document defines typical roles and responsibilities used in OctoAcme project docs and exercises.

---

## Developers

### Role Summary
Developers design, build, test, and deliver software components. They collaborate with product and project leads to implement features that meet acceptance criteria and quality standards.

### Responsibilities
- Implement features and fixes to meet acceptance criteria
- Write and maintain tests and documentation
- Participate in design and code reviews
- Assist in estimating and planning work
- Help identify technical risks and propose mitigations

### Goals
- Deliver reliable, maintainable code
- Reduce cycle time from idea to production
- Maintain high test coverage and observability

### Typical Communication
- Daily standups and sprint planning
- PR descriptions and code review comments
- Technical design docs when needed

---

## Product Managers

### Role Summary
Product Managers define what should be built to deliver customer and business value. They own the product vision, prioritize the backlog, and measure success.

### Responsibilities
- Define problem statements and success metrics
- Prioritize the roadmap and backlog
- Collaborate with stakeholders and engineering on trade-offs
- Validate solutions through user research and metrics

### Goals
- Maximize customer value and impact
- Make clear, data-driven prioritization decisions
- Ensure product-market fit and usability

### Typical Communication
- Weekly alignment with Project Managers and engineering leads
- Roadmap updates and stakeholder briefings
- Acceptance criteria and feature specs

---

## Project Managers

### Role Summary
Project Managers coordinate delivery activities, manage schedules, risks, and communications. They enable the team to deliver on commitments efficiently.

### Responsibilities
- Create and maintain project plans and timelines
- Manage risks, dependencies, and resource constraints
- Facilitate meetings (kickoff, planning, retrospectives)
- Ensure consistent project documentation and status reporting
- Coordinate cross-team and stakeholder communication

### Goals
- Deliver projects on time and within scope
- Minimize unplanned work and escalations
- Maintain transparency and alignment across stakeholders

### Typical Communication
- Weekly status updates and stakeholder reports
- Risk registers and decision logs
- Coordination via project boards and meeting facilitation

---

## Technical Leads / Engineering Leads

### Role Summary
Technical Leads guide engineering decisions and help the delivery team turn product requirements into maintainable, feasible solutions. They provide technical direction without replacing the implementation ownership of Developers.

### Responsibilities
- Facilitate architecture and design decisions and document significant trade-offs
- Break down technical work and support estimates with Developers
- Promote code quality, maintainability, and appropriate engineering practices
- Identify technical risks, integration needs, and dependencies early
- Mentor Developers and support resolution of complex technical issues

### Goals
- Deliver solutions that meet product needs and technical standards
- Keep engineering decisions understandable and sustainable
- Surface technical constraints early enough to inform plans

### Typical Communication
- Design discussions and technical decision records
- Refinement and estimation with Developers and Product Managers
- Delivery risk and dependency updates with Project Managers

### Interactions with Existing Roles
- Partner with Developers on design, implementation, reviews, and technical problem-solving
- Work with Product Managers to explain feasibility and trade-offs while the Product Manager owns product priority
- Give Project Managers estimates, dependencies, and risk updates for planning and tracking

---

## QA / Test Leads

### Role Summary
QA / Test Leads coordinate the test approach and provide visibility into whether work meets acceptance and quality expectations. Testing remains a shared responsibility across the delivery team.

### Responsibilities
- Define test strategy, coverage expectations, and quality checkpoints
- Coordinate manual, automated, integration, and regression testing as appropriate
- Ensure acceptance criteria are testable and identify gaps before implementation is complete
- Track defects and coordinate retesting after fixes
- Report quality risks and readiness evidence

### Goals
- Detect important issues early and reduce escaped defects
- Provide clear evidence of acceptance and release readiness
- Support a consistent, risk-based approach to testing

### Typical Communication
- Test plans, test results, and defect reports
- Acceptance-criteria reviews with Product Managers
- Quality and readiness updates with Project Managers and Technical Leads

### Interactions with Existing Roles
- Collaborate with Developers on testability, test automation, defect triage, and fixes
- Work with Product Managers to clarify acceptance criteria and expected behavior
- Inform Project Managers of test progress, quality risks, and blockers that affect milestones

---

## Release / Delivery Managers

### Role Summary
Release / Delivery Managers coordinate the readiness and execution of releases. Depending on the team, these responsibilities may be assigned to a Project Manager or another delivery role, but ownership should be explicit.

### Responsibilities
- Coordinate release scope, schedule, and readiness checkpoints
- Confirm that required approvals, release notes, smoke tests, and rollback plans are prepared
- Coordinate deployment communications and post-deployment verification
- Track release blockers and ensure they are routed to the responsible owners
- Capture release outcomes and follow-up actions

### Goals
- Make releases predictable, observable, and well-coordinated
- Reduce avoidable deployment risk and confusion during handoffs
- Ensure stakeholders understand release timing and outcomes

### Typical Communication
- Release plans and readiness checklists
- Deployment coordination with Engineering, QA, and Operations
- Release updates for Product Managers, Project Managers, and stakeholders

### Interactions with Existing Roles
- Coordinate with Project Managers on timelines, dependencies, and stakeholder updates
- Confirm scope and business timing with Product Managers
- Work with Developers and Technical Leads on deployment risks and technical readiness
- Coordinate with QA / Test Leads on test completion and release evidence

---

## Security / Compliance Leads

### Role Summary
Security / Compliance Leads help teams identify and address security, privacy, and regulatory requirements applicable to the project. They advise and coordinate controls; accountability for secure implementation remains shared with delivery roles.

### Responsibilities
- Identify applicable security and compliance requirements and review them with the team
- Coordinate threat modeling, security reviews, and control evidence where appropriate
- Track security risks, exceptions, and remediation owners
- Advise on security testing and incident escalation paths
- Escalate unresolved or time-sensitive risks through the agreed security process

### Goals
- Address security and compliance needs early in planning and delivery
- Make security decisions, risks, and exceptions visible
- Reduce preventable exposure and late-stage delivery surprises

### Typical Communication
- Security requirements and review findings
- Risk register updates and remediation tracking
- Coordination with Security on-call or compliance stakeholders when needed

### Interactions with Existing Roles
- Work with Developers and Technical Leads on secure design, implementation, and remediation
- Coordinate with QA / Test Leads on security testing and verification
- Advise Product Managers on security-related product trade-offs and Project Managers on risks, dependencies, and review milestones

---

## Business Analysts / Customer Representatives

### Role Summary
Business Analysts and Customer Representatives bring business context and user needs into discovery and delivery. They clarify requirements and validate workflows; Product Managers retain ownership of product priorities and outcomes.

### Responsibilities
- Gather and clarify business, user, and process requirements
- Document workflows, assumptions, and constraints
- Help translate needs into clear requirements and acceptance examples
- Validate that delivered workflows address the intended problem
- Surface conflicting stakeholder needs or unanswered questions

### Goals
- Reduce ambiguity between customer needs and implementation
- Ensure decisions reflect relevant business and user context
- Improve the usefulness and testability of requirements

### Typical Communication
- Interviews, workshops, and requirement documentation
- Workflow reviews with Product Managers and delivery teams
- Acceptance and feedback sessions with QA and Developers

### Interactions with Existing Roles
- Work with Product Managers to provide evidence and context for prioritization and acceptance criteria
- Clarify requirements with Developers and QA / Test Leads during refinement and testing
- Keep Project Managers informed of stakeholder availability, decisions, and dependencies

---

## Site Reliability / Operations Leads

### Role Summary
Site Reliability / Operations Leads advise on operating services reliably and prepare teams to support what they deliver. Their input should be involved early when operational needs could affect design, schedule, or release readiness.

### Responsibilities
- Define operational readiness needs, including monitoring, alerting, capacity, and support arrangements
- Advise on reliability, resilience, and service-level expectations
- Coordinate operational runbooks and incident response preparation
- Review deployment and rollback plans for operational risks
- Support post-deployment verification and feed operational learnings back to the team

### Goals
- Deliver services that can be observed, supported, and recovered effectively
- Reduce avoidable incidents and improve response readiness
- Make operational ownership clear before release

### Typical Communication
- Readiness reviews, runbooks, and monitoring requirements
- Incident and service-health updates
- Deployment coordination with Release / Delivery Managers and QA

### Interactions with Existing Roles
- Work with Developers and Technical Leads on observability, reliability, and operability requirements
- Coordinate with QA / Test Leads on smoke tests and operational verification
- Advise Project Managers on operational dependencies and release readiness, and Product Managers on reliability trade-offs affecting user outcomes

---

## Stakeholders / Executive Sponsors

### Role Summary
Stakeholders provide relevant expertise, requirements, and feedback. An Executive Sponsor champions the initiative, supports major decisions, and resolves escalations that exceed the delivery team's authority. These terms describe different levels of involvement and should not imply that every stakeholder approves every decision.

### Responsibilities
- Provide timely input and decisions within their area of responsibility
- Help align the initiative with organizational goals and constraints
- Executive Sponsors resolve escalations, support resource alignment, and approve major changes when that authority is assigned to them
- Review progress and outcomes at agreed milestones
- Raise concerns and communicate impacts to affected groups

### Goals
- Ensure project decisions account for strategic and stakeholder needs
- Resolve organizational blockers at the appropriate level
- Support measurable outcomes and adoption

### Typical Communication
- Milestone reviews and stakeholder updates
- Decision requests and escalation discussions
- Outcome reviews with Product Managers and Project Managers

### Interactions with Existing Roles
- Align with Product Managers on customer value, outcomes, and product priorities
- Receive progress and risk updates from Project Managers, who coordinate communications and escalation
- Provide decisions or escalation support to Technical Leads and delivery teams through the agreed decision process, without replacing day-to-day engineering ownership

---

## Applying These Personas
- Not every project needs a separate person for every persona; teams may combine roles on smaller projects, provided ownership and decision authority remain clear.
- Assign responsibilities based on project scope, risk, and applicable compliance needs, and identify the accountable owner for each key activity.
- Use the existing initiation, planning, execution, risk, release, and retrospective processes to make handoffs, dependencies, and escalation paths explicit.

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.
