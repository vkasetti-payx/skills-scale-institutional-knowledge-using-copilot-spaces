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

## Release Managers / Delivery Leads

### Role Summary
Release Managers and Delivery Leads coordinate release readiness and delivery across technical, operational, and business stakeholders. They own deployment coordination, rollback planning, release communications, and post-release verification.

### Responsibilities
- Maintain the release plan and readiness checklist
- Coordinate deployment, rollback, and business-continuity activities
- Communicate release scope, timing, risks, and status
- Verify that quality, operational, and approval gates are complete
- Confirm post-release outcomes and drive follow-up actions

### Goals
- Deliver releases safely and predictably
- Minimize customer and operational disruption
- Make release readiness and exceptions visible

### Typical Communication
- Release planning and go/no-go meetings
- Deployment plans and rollback runbooks
- Release status updates and post-release summaries

### Decision Rights and Escalation
- Recommends go/no-go decisions based on documented readiness and coordinates the approved release.
- Escalates unresolved readiness gaps, rollback decisions, or customer-impact concerns to the Project Manager and Product Manager.
- Final go/no-go authority remains with the role or governance process defined for the project.

### Interactions with Existing Roles
- Developers provide technical readiness, defect status, and implementation support.
- Product Managers confirm release scope, customer impact, and product readiness.
- Project Managers align release activities with the plan, dependencies, risks, and communications.

---

## Quality Assurance (QA) Leads / Test Managers

### Role Summary
QA Leads define and coordinate the test strategy and quality evidence needed to make informed release decisions. They help teams identify quality risks early and ensure defects are understood and resolved.

### Responsibilities
- Define test scope, strategy, ownership, and quality gates
- Coordinate test planning and defect triage
- Confirm that acceptance criteria are testable
- Provide quality status and evidence for release decisions
- Recommend additional testing or mitigations for identified risks

### Goals
- Prevent defects from reaching customers
- Make quality risks and test coverage visible
- Provide consistent evidence for release readiness

### Typical Communication
- Test plans and quality reports
- Defect triage and go/no-go discussions
- Acceptance-criteria and risk reviews

### Decision Rights and Escalation
- Defines test coverage and quality gates within the approved delivery plan.
- Recommends whether quality evidence meets release thresholds and escalates unresolved defects or acceptance gaps to the Product Manager and Project Manager.
- Does not independently change product scope or approved release criteria.

### Interactions with Existing Roles
- Developers collaborate on testability, test automation, and defect resolution.
- Product Managers align acceptance criteria, customer risk, and quality priorities.
- Project Managers include quality milestones, dependencies, and risks in delivery reporting.
- Security and Compliance Leads provide control requirements and review evidence; Release Managers use QA evidence in release decisions.

---

## UX/Design Leads

### Role Summary
UX/Design Leads represent users throughout discovery and delivery. They lead user research, experience strategy, interaction design, visual design, and design-quality reviews.

### Responsibilities
- Translate customer needs and research findings into experience requirements
- Create and maintain interaction and visual design assets
- Facilitate design reviews and usability validation
- Identify usability, accessibility, and adoption risks
- Coordinate design feedback and implementation fidelity

### Goals
- Improve usability and accessibility
- Ensure delivery matches validated product intent
- Reduce rework caused by late user-experience discoveries

### Typical Communication
- Research findings and usability reviews
- Design critiques and design-system discussions
- Prototypes, specifications, and implementation handoffs

### Decision Rights and Escalation
- Approves experience decisions within the established product and design direction.
- Escalates unresolved conflicts between user needs, scope, accessibility requirements, or delivery constraints to the Product Manager and Project Manager.
- Recommends changes to designs or scope; final product priority remains with the Product Manager.

### Interactions with Existing Roles
- Product Managers partner on problem framing, prioritization, and solution validation.
- Developers collaborate on feasibility and accurate implementation of designs.
- Project Managers include design activities and decisions in plans and stakeholder updates.
- UX/Design Leads also gather stakeholder and user feedback and make trade-offs visible for decision-makers.

---

## Business Sponsors / Executive Stakeholders

### Role Summary
Business Sponsors provide strategic direction, funding or priority authority, and decisions for matters that affect business outcomes, scope, or organizational risk.

### Responsibilities
- Approve strategic direction and major investment decisions
- Resolve significant scope, funding, or priority conflicts
- Support risk acceptance and escalation decisions
- Ensure project outcomes remain aligned with organizational goals

### Goals
- Protect strategic and financial value
- Resolve high-impact decisions promptly
- Maintain executive alignment on outcomes and risks

### Typical Communication
- Executive briefings and steering committees
- Decision records and sponsor approvals
- Business outcome reviews

### Decision Rights and Escalation
- Approves strategic direction and major funding or priority decisions within their delegated authority.
- Escalates or resolves cross-organizational conflicts and high-impact scope, risk, or budget decisions.
- Product, project, and delivery leads retain authority for their respective decisions within approved strategy and constraints.

### Interactions with Existing Roles
- Product Managers use sponsor direction to shape outcomes and roadmap priorities.
- Project Managers escalate major risks, dependencies, scope changes, and decisions.
- Release Managers and Delivery Leads coordinate business readiness and customer impact.

---

## Security and Compliance Leads

### Role Summary
Security and Compliance Leads establish security and regulatory obligations, coordinate assessments, and confirm that required controls and evidence are complete.

### Responsibilities
- Define applicable security, privacy, and compliance requirements
- Perform or coordinate threat, control, and compliance reviews
- Track remediation and exceptions
- Validate control evidence and escalation needs
- Advise on release risk and required approvals

### Goals
- Reduce security and compliance risk
- Provide clear, traceable evidence for obligations
- Resolve control gaps before they become delivery blockers

### Typical Communication
- Risk assessments and control reviews
- Remediation plans and exception records
- Security and compliance readiness updates

### Decision Rights and Escalation
- Defines or confirms applicable control requirements and recommends whether findings are adequately remediated.
- Escalates unresolved control gaps, regulatory conflicts, and risk exceptions to the Project Manager and authorized Business Sponsor or governance owner.
- Does not independently authorize risk acceptance unless delegated to do so by the project governance process.

### Interactions with Existing Roles
- Developers implement controls and remediate findings.
- QA Leads validate evidence and incorporate relevant test coverage.
- Project Managers track compliance milestones, risks, dependencies, and escalations.
- Release Managers incorporate approval requirements and exceptions into go/no-go decisions.

---

## Data and Analytics Leads

### Role Summary
Data and Analytics Leads define how project outcomes and customer behavior will be measured. They ensure instrumentation is reliable and translate evidence into actionable findings.

### Responsibilities
- Define measurement plans and success metrics
- Validate data quality, instrumentation, and reporting
- Analyze experiments, adoption, and outcomes
- Communicate findings and limitations to decision-makers
- Recommend follow-up measures or experiments

### Goals
- Improve the reliability of outcome measurements
- Enable evidence-based prioritization and release decisions
- Identify unintended impacts and learning opportunities

### Typical Communication
- Measurement plans and dashboards
- Experiment analyses and outcome reviews
- Data-quality and instrumentation reports

### Decision Rights and Escalation
- Defines measurement and analysis methods within approved project constraints and validates the interpretation of available data.
- Escalates data-quality gaps, unclear success criteria, and significant limitations that could affect decisions to the Product Manager and Project Manager.
- Recommends changes based on evidence; final scope and priority decisions remain with the Product Manager and sponsor governance.

### Interactions with Existing Roles
- Product Managers define success metrics and use findings to prioritize outcomes.
- Developers implement and troubleshoot instrumentation.
- QA Leads validate measurement quality and test relevant scenarios.
- Project Managers track analytics dependencies and incorporate findings into reporting.

---

## Responsibility and Interaction Guidelines

- Primary responsibility for an activity should remain explicit even when an artifact or decision involves multiple roles.
- Handoffs should identify the owner, required inputs, acceptance criteria, and any escalation path.
- Role assignments may be shared or combined in small teams; the team should document who is responsible for each activity rather than assuming overlap is sufficient.
- Major scope, quality, security, release, or funding decisions should be traceable through documented approval and escalation paths.

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.

