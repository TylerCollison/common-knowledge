# Objective Writing Guide

## Overview

Objective writing is the foundation of effective requirements engineering. This guide provides systematic techniques for identifying stakeholders, conducting interviews, and gathering comprehensive objectives (stakeholder needs) that drive system development.

## Methodology
The following methodology MUST be followed when writing objectives

1. Begin the objective gathering process by asking for a list of relevant stakeholders
2. Following the guidelines in the [Stakeholder Identification](#stakeholder-identification) section, ask questions to ensure that all stakeholders have been identified
3. Record all identified stakeholders in `objectives/stakeholders.md` using the format specified in [Standard Markdown Format for Recording Stakeholders](#standard-markdown-format-for-recording-stakeholders)
4. Interview each stakeholder in `objectives/stakeholders.md`, following the guidelines in the [Interview Planning and Preparation](#interview-planning-and-preparation) and [Objective Gathering Methodology](#objective-gathering-methodology) sections. Clearly identify the stakeholder you are interviewing at the start of each interview. Following the specifications in the [Documentation Best Practices](#documentation-best-practices) section, create an `objectives/<stakeholder_name>_objectives.md` file to record all identified objectives at the conclusion of each stakeholder interview.
5. Ensure comprehensive objective gathering is complete by following the guidelines in the [Quality Assurance](#quality-assurance), [Common Challenges and Solutions](#common-challenges-and-solutions), and [Success Criteria](#success-criteria) sections. If there is any failure of Quality Assurance or Success Criteria, go back to step 4 and ask additional clarifying questions as needed. 

## Stakeholder Identification

### Primary Stakeholder Categories

**Direct Stakeholders**
- System users and operators
- System owners and sponsors
- Development and maintenance teams
- Regulatory bodies

**Indirect Stakeholders**
- End customers and beneficiaries
- Support and service organizations
- Competitors and market influencers
- Environmental and community groups

### Standard Markdown Format for Recording Stakeholders

All stakeholders MUST be recorded using the following format in `objectives/stakeholders.md`:

```markdown
## Stakeholder: [Stakeholder Name]

**Role:** [Stakeholder Role/Title]
**Type:** [Direct/Indirect]
**Category:** [User/Developer/Regulator/etc.]
**Contact:** [Contact Information]

### Description
[Brief description of the stakeholder's role and relationship to the system]

### Related Stakeholders
- [Related stakeholder 1]
- [Related stakeholder 2]
```

**Example:**

```markdown
## Stakeholder: Product Manager

**Role:** Product Manager
**Type:** Direct
**Category:** Business Owner
**Contact:** jane.doe@company.com
**Interview Date:** 2024-01-15

### Description
Primary business owner responsible for product success metrics, user satisfaction, and feature prioritization.

### Related Stakeholders
- Development Team
- UX Design Team
- Marketing Team
```

## Interview Planning and Preparation

### Interview Structure

**Interview Framework**
- **Opening** - Set expectations
- **Exploration** - Systematic questioning and follow-up
- **Validation** - Confirm understanding and completeness
- **Closing** - Summarize and outline next steps

### Questioning Techniques

**Open-Ended Questions**
- "What are your primary goals for this system?"
- "What challenges do you currently face?"
- "How would success be measured from your perspective?"

**Probing Questions**
- "Can you elaborate on that goal?"
- "What happens if that condition isn't met?"
- "Are there any exceptions or special cases?"

**Follow-Up Questions**
- "You mentioned X, can you tell me more about Y?"
- "How does that relate to the system's overall purpose?"
- "What would be the impact of changing that objective?"

## Objective Gathering Methodology

### Systematic Exploration

**Domain Understanding**
- Explore the stakeholder's operational environment
- Understand their workflows and processes
- Identify pain points and improvement opportunities

**Functional Objectives**
- What the system must do
- How it should behave under different conditions
- Performance and capacity expectations

**Non-Functional Objectives**
- Quality attributes (reliability, security, usability)
- Constraints (regulatory, technical, operational)
- Interfaces (internal and external)

### Decomposition Strategy

**Top-Down Approach**
- Start with high-level goals and objectives
- Progressively decompose into greater detail
- Ensure traceability back to stakeholder needs

**Iterative Refinement**
- Conduct multiple interview rounds
- Validate understanding with stakeholders
- Refine objectives based on feedback

## Documentation Best Practices

### Recording Interviews

**Comprehensive Notes**
- Capture verbatim stakeholder statements as objectives
- Document context and rationale in notes

**Standard Markdown Format for Recording Objectives**

All interview objectives MUST be recorded using the following format in `requirements/objectives.md`:

```markdown
## Objective: [Brief descriptive title]

**ID:** [Objective ID]
**Stakeholder:** [Stakeholder Name]
**Date:** [Interview Date]
**Priority:** [High/Medium/Low]

### Description
[Description of the objective in the exact words of the stakeholder]

### Notes
[Additional context, stakeholder quotes, or follow-up items]
```

**Example:**

```markdown
## Objective: Improve system response time

**Stakeholder:** Product Manager
**Date:** 2024-01-15
**Priority:** High

### Description
The current system response time of 3 seconds for search queries is causing user frustration. The system should have sub-1-second response times for core functionality to improve user satisfaction and retention.

### Notes
Stakeholder emphasized that "users expect instant results like Google search." Follow-up needed to clarify acceptable trade-offs between speed and data freshness.
```

## Quality Assurance

### Completeness Checks

**Coverage Verification**
- All identified stakeholders interviewed
- All stakeholder concerns addressed
- No gaps in objective coverage

**Consistency Validation**
- Objectives don't conflict with each other
- Terminology used consistently
- Alignment with organizational goals

## Common Challenges and Solutions

### Conflicting Objectives

**Challenge**: Stakeholders have competing or contradictory needs
**Solution**:
- Document trade-offs
- Establish prioritization criteria

### Vague or Ambiguous Objectives

**Challenge**: Stakeholders express needs in unclear terms
**Solution**:
- Use specific questioning techniques
- Provide examples and scenarios
- Validate understanding through restatement

## Success Criteria

- **Comprehensive Coverage**: All relevant stakeholders identified and interviewed
- **Clear Documentation**: Objectives accurately captured and organized
- **Stakeholder Validation**: Objectives confirmed by originating stakeholders