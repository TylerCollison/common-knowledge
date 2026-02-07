# Requirements Analysis Glossary

## Overview

This glossary defines key terminology used throughout the requirements analysis documentation. Understanding these terms is essential for effective communication and consistent application of requirements engineering practices.

## Core Terminology

### A

**Actor**
- **Definition**: An external entity that interacts with the system but is not the primary subject of a requirement
- **Context**: In SysML modeling, actors represent roles played by entities external to the subject
- **Related**: Stakeholder, Subject

**Assumption**
- **Definition**: A condition that must be true for a requirement to be valid
- **Context**: Documented as part of requirement statements to clarify scope
- **Example**: "The system shall operate in temperatures from -20°C to 50°C (assumptions: standard atmospheric pressure)"

### C

**Component**
- **Definition**: A distinct part or element of a system to which requirements apply
- **Context**: The specific element referenced in requirement statements ("The <component> shall...")
- **Related**: System, Subsystem

**Constraint**
- **Definition**: A limitation or condition that restricts design choices
- **Context**: Formal expressions in SysML that define what must be satisfied
- **Types**: Required constraints, Assumed constraints

### D

**Decomposition**
- **Definition**: The process of breaking down high-level requirements into more detailed, specific requirements
- **Context**: Hierarchical organization of requirements from system level to component level
- **Related**: Hierarchy, Traceability

### F

**Functional Requirement**
- **Definition**: A requirement that specifies what a system should do
- **Context**: Describes behaviors, functions, and capabilities
- **Example**: "The system shall authenticate users before granting access"

### N

**Non-Functional Requirement**
- **Definition**: A requirement that specifies how well a system performs its functions
- **Context**: Quality attributes like performance, security, reliability
- **Example**: "The system shall respond to user requests within 2 seconds"

### Q

**Quality Attribute**
- **Definition**: A characteristic that affects system quality rather than functionality
- **Context**: Non-functional requirements focusing on how the system behaves
- **Examples**: Performance, Security, Reliability, Usability

### R

**Requirement**
- **Definition**: A statement of need that a system must satisfy
- **Context**: Formal specification following the format "The <component> shall <verb> <description>"
- **Quality Criteria**: Clear, Concise, Complete, Verifiable, Consistent

**Requirement Definition**
- **Definition**: In SysML, a formal specification of requirements including constraints and parameters
- **Context**: Template that can be reused and specialized for different contexts
- **Related**: Requirement Usage, Constraint

### S

**Stakeholder**
- **Definition**: Any person or organization with an interest in the system
- **Context**: Source of requirements and validation of requirement accuracy
- **Types**: Direct stakeholders, Indirect stakeholders

**Subject**
- **Definition**: The primary entity to which a requirement applies
- **Context**: In SysML, the distinguished parameter identifying the constrained entity
- **Example**: In "The vehicle shall...", "vehicle" is the subject

### T

**Traceability**
- **Definition**: The ability to follow relationships between requirements and their sources
- **Context**: Links between stakeholder needs, requirements, and verification methods
- **Importance**: Ensures all stakeholder concerns are addressed

**Verifiable**
- **Definition**: A quality of requirements that allows objective testing and validation
- **Context**: Requirements must include measurable criteria for verification
- **Example**: "Response time shall be less than 500ms" is verifiable; "Response time shall be fast" is not

## SysML v2 Specific Terminology

### A

**Attribute**
- **Definition**: A characteristic or property of an element in SysML
- **Context**: Used in requirement definitions to specify parameters for constraints
- **Example**: `attribute massActual : MassValue;`

### C

**Concern**
- **Definition**: A stakeholder interest or worry that should be addressed by the system
- **Context**: Modeled as special kinds of requirements in SysML
- **Related**: Stakeholder, Requirement

**Constraint Expression**
- **Definition**: A formal mathematical expression defining a constraint
- **Context**: Used in SysML to specify precise conditions
- **Example**: `{ massActual <= massRequired }`

### D

**Data Type**
- **Definition**: A classification of data that defines possible values and operations
- **Context**: Used in SysML to specify the types of attributes and parameters
- **Examples**: `MassValue`, `TimeValue`, `PercentageValue`

### F

**Frame**
- **Definition**: The act of including a concern within a requirement definition
- **Context**: In SysML, concerns are framed to ensure they are addressed
- **Syntax**: `frame concern concernName : ConcernDefinition`

### P

**Parameter**
- **Definition**: A variable in a requirement definition that can be bound to specific values
- **Context**: Subject, actor, and stakeholder are special parameter types
- **Types**: Subject parameter, Actor parameter, Stakeholder parameter

### R

**Requirement Usage**
- **Definition**: An instance of a requirement definition with specific parameter bindings
- **Context**: Specializes a requirement definition for a particular context
- **Example**: `requirement vehicleMaxMass : MaximumMass { subject vehicle : Vehicle; }`

### S

**Specialization**
- **Definition**: The relationship where one element inherits characteristics from another
- **Context**: Used in SysML for type hierarchies and requirement refinement
- **Syntax**: `specializes` keyword

## Process Terminology

### I

**Interview**
- **Definition**: A structured conversation with stakeholders to gather needs
- **Context**: Primary method for requirements elicitation
- **Techniques**: Open-ended questions, Probing questions, Follow-up questions

### N

**Needs Gathering**
- **Definition**: The process of collecting stakeholder requirements and expectations
- **Context**: First phase of requirements analysis
- **Methods**: Interviews, Workshops, Document analysis

### V

**Validation**
- **Definition**: Confirming that requirements accurately represent stakeholder needs
- **Context**: Process of verifying requirements with stakeholders
- **Related**: Verification, Traceability

**Verification**
- **Definition**: Confirming that the implemented system meets the specified requirements
- **Context**: Testing and evaluation against requirement criteria
- **Methods**: Testing, Analysis, Demonstration, Inspection

## Quality Attribute Terminology

### C

**Completeness**
- **Definition**: The quality of addressing all stakeholder needs and system aspects
- **Context**: Requirement quality criterion ensuring no gaps in coverage
- **Verification**: Stakeholder validation, Coverage analysis

**Consistency**
- **Definition**: The quality of requirements not conflicting with each other
- **Context**: Requirement quality criterion ensuring logical harmony
- **Verification**: Conflict analysis, Peer review

### U

**Unambiguous**
- **Definition**: The quality of having only one possible interpretation
- **Context**: Requirement quality criterion preventing misunderstandings
- **Verification**: Review by multiple stakeholders, Terminology definition

## Modeling Concepts

### H

**Hierarchical Decomposition**
- **Definition**: Organizing requirements in a tree-like structure from general to specific
- **Context**: System → Subsystem → Component requirements
- **Benefit**: Improves traceability and manageability

### T

**Template**
- **Definition**: A reusable requirement pattern that can be specialized
- **Context**: In SysML, requirement definitions serve as templates
- **Example**: A generic performance requirement template specialized for specific components

## Cross-References

### Between Documents

**Stakeholder Analysis Connections**
- **Interview Techniques** → See [Stakeholder Analysis](stakeholder-analysis.md)
- **Needs Gathering Methods** → See [Stakeholder Analysis](stakeholder-analysis.md)
- **Validation Procedures** → See [Workflow Integration](workflow-integration.md)

**Requirements Writing Connections**
- **Format Standards** → See [Requirements Writing](requirements-writing.md)
- **Quality Criteria** → See [Requirements Writing](requirements-writing.md)
- **Verification Methods** → See [Requirements Writing](requirements-writing.md)

**SysML Modeling Connections**
- **Syntax and Patterns** → See [SysML Modeling](../sysmlv2/sysml-requirements-modeling.md)
- **Formal Expressions** → See [SysML Modeling](../sysmlv2/sysml-requirements-modeling.md)
- **Constraint Definition** → See [SysML Modeling](../sysmlv2/sysml-requirements-modeling.md)

### Process Flow Connections

**End-to-End Workflow**
- **Complete Process** → See [Workflow Integration](workflow-integration.md)
- **Integration Points** → See [Workflow Integration](workflow-integration.md)
- **Quality Assurance** → See [Workflow Integration](workflow-integration.md)

**Practical Application**
- **Real Examples** → See [Examples](examples.md)
- **Case Studies** → See [Examples](examples.md)
- **Common Mistakes** → See [Examples](examples.md)

## Acronyms and Abbreviations

### A
**AV** - Autonomous Vehicle (used in examples)

### E
**EC** - E-Commerce (used in examples)

### S
**SysML** - Systems Modeling Language

### Common Prefixes in Requirement IDs
- **FUNC** - Functional requirements
- **PERF** - Performance requirements
- **SEC** - Security requirements
- **INT** - Interface requirements
- **SAF** - Safety requirements

## Frequently Confused Terms

### Requirement vs. Constraint
- **Requirement**: Broad statement of need from stakeholders
- **Constraint**: Specific limitation that must be satisfied

### Stakeholder vs. Actor
- **Stakeholder**: Has concerns about the system
- **Actor**: Interacts with the system but is external to it

### Validation vs. Verification
- **Validation**: Are we building the right system? (Stakeholder perspective)
- **Verification**: Are we building the system right? (Engineering perspective)

## Update History

This glossary will be updated as new terminology is introduced or existing definitions are refined. Contributions and suggestions for additional terms are welcome.

## Related Documentation

- **[README](README.md)** - Overview and navigation guide
- **[Stakeholder Analysis](stakeholder-analysis.md)** - Interview and needs gathering techniques
- **[Requirements Writing](requirements-writing.md)** - Standards for requirement formulation
- **[Workflow Integration](workflow-integration.md)** - End-to-end process guidance
- **[Examples](examples.md)** - Practical application examples
- **[SysML Modeling](../sysmlv2/sysml-requirements-modeling.md)** - Formal specification techniques