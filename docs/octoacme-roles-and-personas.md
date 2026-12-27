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
Product Managers define what should be built to deliver customer and business value. They own the product vision, prioritize the backlog, and measure outcomes.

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
- Weekly alignment with PM and engineering leads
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

## QA/Testing Lead

### Role Summary
QA/Testing Leads define and oversee test strategy, validate acceptance criteria, and maintain quality gates throughout delivery.

### Responsibilities
- Define test approaches for unit, integration, end-to-end, and manual testing
- Translate acceptance criteria into test plans and quality checks
- Track defects, quality risks, and release-blocking issues
- Coordinate test readiness and validation before demonstrations and releases

### Goals
- Prevent defects from reaching production
- Provide clear, repeatable evidence that acceptance criteria are met
- Improve test coverage and feedback cycles

### Interactions with Existing Roles
- Works with **Developers** on testability, defect reproduction, and resolution
- Aligns **acceptance criteria** and validation priorities with Product Managers
- Reports quality risks and testing dependencies to Project Managers
- Provides validation status to the Release Manager

### Typical Communication
- Test planning and refinement sessions
- Daily defect triage and quality-risk updates
- Release readiness reviews

### Escalation and Boundaries
Escalate unresolved release-blocking defects or quality risks through the Project Manager and Product Manager. The QA/Testing Lead owns test strategy and validation; Product Managers retain product acceptance decisions.

---

## Technical Lead / Architect

### Role Summary
Technical Leads provide technical direction, resolve cross-component design risks, and promote maintainable and scalable implementation decisions.

### Responsibilities
- Establish and review technical design and implementation approaches
- Identify architectural dependencies, constraints, and technical risks
- Guide code, design, and integration reviews
- Support estimates and delivery sequencing for complex work

### Goals
- Deliver reliable, maintainable, and scalable solutions
- Reduce avoidable technical debt and integration failures
- Create clear technical decision points and ownership

### Interactions with Existing Roles
- Partners with **Developers** on design, code quality, and technical problem solving
- Helps Product Managers understand feasibility, trade-offs, and delivery options
- Helps Project Managers identify technical dependencies, estimates, and schedule risks
- Coordinates with QA/Testing Leads on testability and observability

### Typical Communication
- Technical design reviews and architecture forums
- Delivery planning and estimation sessions
- Cross-team dependency and risk discussions

### Escalation and Boundaries
Escalate unresolved cross-team technical decisions or material delivery impacts to the Project Manager and Product Manager. The Technical Lead guides implementation and owns technical recommendations; delivery and product trade-offs remain shared team decisions.

---

## Release Manager

### Role Summary
Release Managers own release readiness coordination, deployment scheduling, and go/no-go preparation across delivery and operations teams.

### Responsibilities
- Maintain the release plan and deployment window
- Confirm that acceptance criteria, tests, security checks, and approvals are complete
- Coordinate rollback and mitigation plans
- Prepare release notes and stakeholder communications

### Goals
- Release changes safely and predictably
- Minimize deployment risk and customer impact
- Ensure teams have clear ownership before and after deployment

### Interactions with Existing Roles
- Confirms implementation and release readiness with **Developers**
- Coordinates timing and stakeholder announcements with Project Managers
- Uses acceptance and quality evidence from QA/Testing Leads
- Reviews production risk and operational readiness with Operations / On-call Leads
- Partners with Product Managers on the release scope and customer impact

### Typical Communication
- Release readiness reviews
- Deployment planning and status updates
- Post-deployment verification and handoffs

### Escalation and Boundaries
Escalate failed checks, unresolved risks, or uncertain rollback plans before approving a release. The Release Manager coordinates release execution but does not replace the technical, product, or quality decision owners.

---

## Stakeholder Liaison / Business Analyst

### Role Summary
Stakeholder Liaisons gather and clarify business needs, maintain stakeholder alignment, and ensure requirements are understood consistently across the team.

### Responsibilities
- Capture stakeholder needs, constraints, and dependencies
- Clarify requirements and document decision rationale
- Facilitate requirement reviews and stakeholder feedback
- Communicate approved changes and unresolved questions

### Goals
- Improve requirement accuracy and shared understanding
- Surface stakeholder impacts early
- Keep delivery decisions traceable to business needs

### Interactions with Existing Roles
- Helps **Product Managers** define outcomes, priorities, and measurable success
- Helps Project Managers plan stakeholder decisions and communications
- Clarifies requirements and edge cases with **Developers**
- Supports QA/Testing Leads by reviewing acceptance criteria and scenarios

### Typical Communication
- Stakeholder interviews and discovery sessions
- Requirements and acceptance reviews
- Decision and dependency updates

### Escalation and Boundaries
Escalate conflicting stakeholder needs or decisions that exceed approved scope to the Product Manager and Project Manager. This role clarifies and communicates stakeholder inputs; priority and scope decisions remain with the Product Manager.

---

## Security Lead / Security Champion

### Role Summary
Security Leads or Champions define security expectations, identify delivery risks, and coordinate security response within the project.

### Responsibilities
- Review security requirements and threat considerations
- Promote secure design and implementation practices
- Coordinate security testing, vulnerability remediation, and exceptions
- Support incident triage and escalation

### Goals
- Reduce security exposure across the delivery lifecycle
- Make security decisions and exceptions visible
- Improve secure-by-design implementation

### Interactions with Existing Roles
- Advises **Developers** on secure implementation and remediation
- Coordinates security validation with QA/Testing Leads
- Reports high-impact risks and mitigation needs to Project Managers
- Supports Product Managers by explaining security trade-offs and customer impact
- Works with Operations / On-call Leads during security incidents

### Typical Communication
- Threat modeling and security design reviews
- Vulnerability triage and remediation planning
- Security incident updates

### Escalation and Boundaries
Escalate critical vulnerabilities, active incidents, or unresolved security blockers through the security incident runbook and notify Security on-call. The Security Lead also informs the Project Manager and Sponsor as required. The Security Lead owns security guidance and risk visibility; delivery teams remain responsible for approved mitigations.

---

## Operations / On-call Lead

### Role Summary
Operations / On-call Leads provide operational ownership for observability, production readiness, incident response, and operational handoff.

### Responsibilities
- Define operational readiness requirements and monitoring needs
- Maintain runbooks and incident-response procedures
- Coordinate deployments and post-deployment verification
- Triage production incidents and capture follow-up actions

### Goals
- Keep production services observable and recoverable
- Reduce incident frequency and response time
- Ensure a clear handoff from delivery to operations

### Interactions with Existing Roles
- Works with **Developers** on observability, deployability, diagnostics, and fixes
- Coordinates deployment risk and rollback readiness with Release Managers
- Reports operational dependencies and incidents to Project Managers
- Aligns incident impact and customer communication with Product Managers
- Supports QA/Testing Leads with production-like and smoke testing

### Typical Communication
- Operational readiness reviews
- Incident channels and status updates
- Post-incident retrospectives and runbook updates

### Escalation and Boundaries
Activate incident response and the documented escalation path for critical production issues. The Operations / On-call Lead owns operational readiness and response coordination; application fixes remain with Developers, unless another named owner is assigned.

---

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.

