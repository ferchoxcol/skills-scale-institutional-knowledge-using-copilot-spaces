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

## QA / Testing Lead

### Role Summary
The QA / Testing Lead owns test strategy, quality gates, and acceptance validation. The role may be assigned to a dedicated tester or shared by team members on smaller projects.

### Responsibilities
- Define test approaches for unit, integration, end-to-end, security, and manual acceptance testing
- Translate acceptance criteria into test scenarios and quality checks
- Track defects, test coverage, and release readiness
- Recommend release blockers and agree mitigations with delivery stakeholders
- Improve testability and defect-prevention practices with the delivery team

### Goals
- Deliver software that meets agreed functional and quality criteria
- Detect defects early and reduce production regressions
- Keep quality evidence and release decisions visible

### Interactions with existing roles
- Works with Developers on testability, test coverage, and defect resolution.
- Partners with Product Managers to validate acceptance criteria and customer impact.
- Coordinates with Project Managers on test timelines, readiness risks, and escalation.
- Supports stakeholders by reporting quality status and outstanding release risks.

### Typical Communication
- Test plans and acceptance test results
- Defect triage and quality-risk reports
- Release readiness reviews

---

## Scrum Master / Delivery Facilitator

### Role Summary
The Scrum Master / Delivery Facilitator improves team flow, facilitates agreed ceremonies, and helps remove team-level impediments. They complement, rather than replace, the Project Manager's broader coordination responsibilities.

### Responsibilities
- Facilitate sprint planning, standups, reviews, and retrospectives
- Surface blockers and facilitate resolution within the delivery team
- Improve flow, team agreements, and continuous improvement practices
- Help maintain realistic team capacity and work-in-progress limits
- Coach teams on self-management and constructive collaboration

### Goals
- Improve predictability and sustainable delivery pace
- Reduce avoidable interruptions and coordination delays
- Strengthen team ownership and learning

### Interactions with existing roles
- Works with Developers to remove team-level blockers and improve flow.
- Partners with Product Managers to keep the backlog ready and priorities understood.
- Coordinates with Project Managers on dependencies, scope changes, and cross-team escalation.
- Uses stakeholder feedback in reviews while keeping the delivery team focused on agreed outcomes.

### Typical Communication
- Ceremony facilitation and team working agreements
- Impediment logs and flow metrics
- Retrospective action follow-up

---

## Release / Change Manager

### Role Summary
The Release / Change Manager coordinates release readiness, deployment activities, change approvals, and rollback preparedness.

### Responsibilities
- Plan release windows and coordinate deployment steps
- Maintain release, rollback, and mitigation plans
- Track deployment dependencies and required approvals
- Verify that quality gates and release evidence are complete
- Coordinate stakeholder announcements and operational handoff

### Goals
- Make releases repeatable, low-risk, and observable
- Keep decision-makers informed of change timing and impact
- Restore service quickly when a release causes problems

### Interactions with existing roles
- Works with Developers on deployment artifacts, feature readiness, and rollback support.
- Partners with QA / Testing on smoke tests and release verification.
- Coordinates with Project Managers on schedule, communications, and stakeholder approval.
- Coordinates with Operations / Support Leads and Security / Compliance Leads when their readiness or approvals are required.

### Typical Communication
- Release plans and change records
- Deployment and rollback checklists
- Release status and stakeholder announcements

---

## Operations / Support Lead

### Role Summary
The Operations / Support Lead represents operational readiness, production support, and customer support needs throughout delivery.

### Responsibilities
- Define monitoring, alerting, support, and runbook requirements
- Validate operational readiness before release
- Track support trends and recurring production issues
- Coordinate incident triage, escalation, and follow-through
- Represent support impact in prioritization and risk discussions

### Goals
- Improve service reliability and customer experience
- Enable fast detection and resolution of production issues
- Reduce repeat incidents and operational burden

### Interactions with existing roles
- Works with Developers on observability, diagnostics, and fixes.
- Partners with Release / Change Managers on handoff, deployment verification, and rollback readiness.
- Shares customer and incident insights with Product Managers for backlog prioritization.
- Alerts Project Managers and stakeholders to service-level risks and escalations.

### Typical Communication
- Operational readiness reviews and runbooks
- Service health and support trend reports
- Incident summaries and escalation updates

---

## Security / Compliance Lead

### Role Summary
The Security / Compliance Lead identifies applicable requirements and advises teams on security and compliance risks, controls, and approvals.

### Responsibilities
- Define relevant security and compliance requirements
- Review designs and releases for significant risk
- Coordinate security testing and remediation priorities
- Track exceptions, evidence, and required approvals
- Support incident response and controlled disclosure processes

### Goals
- Reduce security and compliance risk without blocking appropriate delivery
- Keep required controls and evidence traceable
- Promote secure-by-default implementation practices

### Interactions with existing roles
- Works with Developers on threat mitigation, secure implementation, and remediation.
- Partners with QA / Testing on security tests and validation evidence.
- Supports Project Managers by recording risks, approvals, and decision deadlines.
- Coordinates with stakeholders and Release / Change Managers on exceptions and release conditions.

### Typical Communication
- Risk assessments and control checklists
- Security review findings and remediation plans
- Compliance evidence and exception decisions

---

## Executive Sponsor / Decision Owner

### Role Summary
The Executive Sponsor / Decision Owner provides organizational direction, funding or resource support, and authority to resolve high-impact trade-offs.

### Responsibilities
- Confirm alignment with strategic objectives and resource priorities
- Resolve escalated decisions that exceed delivery-team authority
- Remove organizational barriers and unblock critical dependencies
- Review progress against major business outcomes and risk thresholds
- Support accountable acceptance of project outcomes

### Goals
- Keep delivery aligned to business priorities
- Enable timely decisions on material trade-offs
- Ensure sponsors and delivery teams share accountability for outcomes

### Interactions with existing roles
- Works with Product Managers to confirm outcomes, prioritization, and customer or business value.
- Supports Project Managers when major risks, resources, or cross-organizational dependencies require escalation.
- Reviews recommendations from QA / Testing, Security / Compliance, and Operations / Support Leads for decisions with material impact.
- Communicates strategic direction and decisions to stakeholders.

### Typical Communication
- Sponsor reviews and milestone decisions
- Escalation summaries with options and recommendations
- Strategic progress and outcome updates

---

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.

