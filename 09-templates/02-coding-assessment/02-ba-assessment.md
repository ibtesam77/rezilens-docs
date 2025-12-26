# Business Analyst Assignment: GRC Solution Requirements


## Scenario

A mid-sized financial services company needs a GRC solution to manage:

- Regulatory compliance tracking (SOX, GDPR, PCI-DSS)
- Risk assessments and mitigation plans
- Policy management and attestations
- Audit trails and reporting

## Your Task

### Part 1: Requirements Analysis

Review the scenario and produce:

1. **User Stories** - Write 5-7 detailed user stories for the risk assessment module, including acceptance criteria
2. **Stakeholder Map** - Identify key stakeholders and their concerns
3. **Success Metrics** - Define 3-5 KPIs to measure solution effectiveness

### Part 2: Technical Specification

For the "Risk Assessment Workflow" feature, create:

1. **Functional Requirements Document** covering:
    - User workflow (create → review → approve → monitor)
    - Data model requirements (what entities/relationships are needed)
    - Business rules and validation logic
2. **API Contract Design**:
    - Define 3-4 RESTful API endpoints needed for risk assessment CRUD operations
    - Include request/response structures (JSON format)
    - Specify status codes and error handling
3. **Database Schema Proposal**:
    - Design tables for Risk, Control, and Assessment entities
    - Show relationships and key fields
    - Consider audit trail requirements

### Part 3: Technical Trade-offs 

Write a brief analysis addressing:

- Should risk scoring be calculated client-side (Vue.js) or server-side? Why?
- How would you handle concurrent edits to the same risk assessment?
- What data should be cached vs. fetched real-time?

## Deliverables

Submit a document (PDF or Markdown) containing all three parts. Include diagrams where helpful (workflow, ERD, etc.).

## Evaluation Criteria

- **Business Acumen**: Understanding of GRC domain and user needs
- **Technical Depth**: Feasibility and clarity of technical specifications
- **Communication**: Clear documentation that both business and dev teams can use
- **Critical Thinking**: Rationale behind design decisions