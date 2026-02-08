# Requirements Writing Guide

## Overview

This guide establishes standards for writing clear, verifiable requirements that effectively communicate stakeholder needs to engineering teams. Well-written requirements form the foundation for successful system development.

## Methodology

The following methodology MUST be followed when writing requirements: 

1. Analyze all objectives recorded in `objectives/*_objectives.md`
2. Following the format specified in the [Standard Format](#standard-format) section and the guidelines provided in the [Quality Criteria](#quality-criteria), [Best Practices](#best-practices), [Coverage Areas](#coverage-areas), [Types of Assumptions](#types-of-assumptions), and [Common Pitfalls to Avoid](#common-pitfalls-to-avoid) sections: 

   1. Breakdown all objectives into system-level requirements (as defined in the [System Level Requirements](#system-level-requirements) section) and record the system-level requirements in `requirements/system-requirements.md` according to the format specified in the [Requirement Template](#requirement-template) section
   4. Based on the system-level requirements, identify the logical subsystems of the overall system
   3. For each identified subsystem, further breakdown system-level requirements into subsystem requirements (as defined in the [Subsystem Requirements](#system-level-requirements) section) and record the subsystem requirements in `requirements/<subsystem_name>/<subsystem_name>-requirements.md` according to the format specified in the [Requirement Template](#requirement-template) section. This should be done one subsystem at a time.
   4. Based on the subsystem-level requirements, identify the logical components of each subsystem
   5. For each identified component, further breakdown system-level requirements into component requirements (as defined in the [Component Requirements](#component-requirements) section) and record the component requirements in `requirements/<subsystem_name>/<component_name>-requirements.md` according to the format specified in the [Requirement Template](#requirement-template) section. This should be done one component at a time. 

3. Use a sub-agent to independently review all documentation to ensure all criteria in the [Quality Checklist](#quality-checklist) have been completed successfully. If any issues/improvements are found during review, resolve them and re-review all documentation. Repeat this review-fix cycle until there are no review comments remaining.  

Ask clarifying questions throughout this process as needed. 

## Standard Format

### Basic Structure

All requirements MUST follow this standard format:

```
"The <component> shall <verb> <description_of_action>"
```

**Components:**
- **<component>**: The system component or element the requirement applies to
- **<verb>**: The action to be performed (do, perform, provide, measure, etc.)
- **<description_of_action>**: Clear description of what should be accomplished

### Examples

**Valid Requirements:**
- "The GPU shall have a mass of 100 grams"
- "The database shall provide data retrieval within 2 seconds"
- "The user interface shall display error messages in red"

**Invalid Requirements:**
- "The system should be fast" (vague, not measurable)
- "The component shall not fail" (negative statement)
- "Use encryption for security" (implementation detail)

## Quality Criteria

### Clear
- Unambiguous language
- Single interpretation possible
- No technical jargon without definition

### Concise
- Direct and to the point
- No unnecessary words
- Focus on essential information

### Complete
- Covers all necessary aspects
- Includes performance criteria where applicable
- Addresses error conditions

### Verifiable
- Can be tested objectively
- Includes measurable criteria
- Defines success conditions

### Consistent
- No conflicts with other requirements
- Uses consistent terminology
- Follows established patterns

### Unambiguous
- Only one possible interpretation
- Clear scope and boundaries
- Well-defined terms

### Concrete
- Specific and detailed
- Avoids vague language
- Provides exact specifications

### Achievable
- Technically feasible
- Realistic constraints
- Within project scope

## Best Practices

### Single Thought Principle

Each requirement should express only one complete thought with one subject and one predicate:

**Good:** "The processor shall execute 1 million instructions per second"
**Bad:** "The processor shall execute 1 million instructions per second and support multi-threading"

### Positive Statements Only

Requirements must state what should happen, not what should not happen:

**Good:** "The system shall validate user credentials"
**Bad:** "The system shall not allow unauthorized access"

### Implementation-Free

Requirements should specify what is needed, not how to achieve it:

**Good:** "Data shall be protected during transmission"
**Bad:** "Use AES-256 encryption for data transmission"

### Quantitative Language

Use measurable terms whenever possible:

**Good:** "Response time shall be less than 500 milliseconds"
**Bad:** "Response time shall be fast"

## Coverage Areas

### Functional Requirements
- What the system must do
- How it should behave under different conditions
- Performance and capacity expectations

### Non-Functional Requirements
- Quality attributes (reliability, security, usability)
- Constraints (regulatory, technical, operational)

### Interface Requirements

**Internal Interfaces**
- Component-to-component interactions
- Data exchange formats
- Communication protocols

**External Interfaces**
- System-to-system interactions
- User interface specifications
- Hardware interfaces

### Error Handling

**Detection**
- Error condition identification
- Fault detection mechanisms
- Monitoring requirements

**Reporting**
- Error notification methods
- Logging specifications
- Alert mechanisms

**Handling**
- Recovery procedures
- Graceful degradation
- Backup systems

**Recovery**
- Restart procedures
- Data restoration
- System reset capabilities

### Safety Requirements

**Hazard Prevention**
- Risk mitigation measures
- Safety interlocks
- Emergency shutdown procedures

**Safety Standards**
- Regulatory compliance
- Industry standards
- Certification requirements

### Security Requirements

**Access Control**
- Authentication mechanisms
- Authorization levels
- Privilege management

**Data Protection**
- Encryption requirements
- Data integrity
- Privacy considerations

## Assumptions Documentation

### Types of Assumptions

**Environmental Assumptions**
- Operating conditions
- External dependencies
- Infrastructure requirements

**Usage Assumptions**
- User behavior patterns
- Workload characteristics
- Operational scenarios

**Technical Assumptions**
- Platform capabilities
- Integration constraints
- Performance baselines

## Hierarchical Organization

### System Level Requirements
- High-level system capabilities
- Overall performance criteria
- Integration requirements

### Subsystem Requirements
- Component-specific functionality
- Interface specifications
- Performance targets

### Component Requirements
- Detailed implementation specifications
- Technical constraints
- Quality attributes

## Common Pitfalls to Avoid

### Ambiguity Issues

**Vague Terms**
- Avoid: "fast," "reliable," "user-friendly"
- Use: specific measurements and criteria

**Multiple Interpretations**
- Ensure each requirement has only one meaning
- Define technical terms explicitly

### Scope Problems

**Overly Broad**
- Requirements that cover multiple functions
- Break into smaller, focused requirements

**Implementation Bias**
- Specifying solutions instead of needs
- Focus on what, not how

### Consistency Errors

**Conflicting Requirements**
- Ensure requirements don't contradict each other
- Maintain requirement traceability to objectives

**Terminology Inconsistency**
- Use consistent naming conventions
- Define and use standard terminology

## Templates and Examples

### Requirement Template

Requirements MUST be recorded using the following format in `requirements/requirements.md`

```markdown
## Requirement: [Brief descriptive title]

**Requirement ID:** [Unique identifier for the requirement]
**Objective ID:** [Unique identifier of the objective from which this requirement is derived]
**Statement:** "The [component] shall [verb] [description]"
**Assumptions:** [List of assumptions or "None"]
**Verification Method:** [Testing approach]
**Priority:** [High/Medium/Low]
**Source:** [Stakeholder or origin]

### Success Criteria
- [ ] [Measurable criterion 1]
- [ ] [Measurable criterion 2]
- [ ] [Measurable criterion 3]

### Constraints
- [Constraint 1]
- [Constraint 2]

### Assumptions
- [Assumption 1]
- [Assumption 2]

### Related Requirements
- [Related requirement 1]
- [Related requirement 2]
```

### Complete Example

```markdown
## Requirement: Authentication System Response Time

**Requirement ID:** SYS-001
**Objective ID:**  OBJ-001
**Statement:** "The authentication system shall verify user credentials within 2 seconds"
**Assumptions:** Standard network conditions, typical user database size
**Verification Method:** Performance testing with simulated user load
**Priority:** High
**Source:** Security stakeholder interview

### Success Criteria
- [ ] Verifications complete within 1 second for 95% of requests
- [ ] System maintains performance under 100 concurrent users

### Constraints
- Must work with existing database infrastructure
- Cannot require complete system redesign

### Assumptions
- Standard network conditions
- Typical dataset size of 1 million records

### Related Objectives
- Optimize database indexing
- Implement caching layer
```

## Quality Checklist

### Pre-Submission Review

- [ ] Follows standard format
- [ ] Uses quantitative language
- [ ] Contains only positive statements
- [ ] Free of implementation details
- [ ] Expresses single thought
- [ ] Includes appropriate assumptions
- [ ] Clearly verifiable
- [ ] Consistent with other requirements

### Peer Review Criteria

- [ ] Understandable to target audience
- [ ] Technically accurate
- [ ] Complete and comprehensive
- [ ] Aligns with stakeholder needs
- [ ] Properly scoped