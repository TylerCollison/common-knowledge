# SysML v2 Requirements Modeling Guide

## Overview

SysML v2 provides a formal, textual notation for modeling requirements that enables precise specification, traceability, and validation. This guide covers the syntax, patterns, and best practices for requirements modeling using SysML v2.

## Requirement Definitions

### Basic Structure

A requirement definition is a kind of constraint definition that specifies stakeholder-imposed constraints. Requirements contain both informal text statements and formal constraint expressions.

```sysml
requirement def <'ID'> RequirementName {
    doc /* Informal description */
    // Formal constraints and parameters
}
```

### Key Components

**Requirement Definition**
- Formal specification of stakeholder constraints
- Can include both text statements and constraint expressions
- Serves as a template for reuse

**Required Constraints**
- Conditions that must be satisfied for requirement fulfillment
- Specified using `require constraint` or `require` keywords

**Assumed Constraints**
- Conditions under which required constraints apply
- Specified using `assume constraint` or `assume` keywords

## Subject Modeling

### Subject Parameter

Every requirement has a subject parameter representing the entity being constrained:

```sysml
requirement def MaximumMass {
    subject component : ComponentType;
    attribute massActual : MassValue;
    attribute massRequired : MassValue;
    assume constraint { massRequired > 0[kg] }
    require constraint { massActual <= massRequired }
}
```

### Subject Specialization

Requirements can specialize subjects for more specific contexts:

```sysml
requirement vehicleMaximumMass : MaximumMass {
    subject vehicle : Vehicle;
    attribute :>> massActual = vehicle.totalMass;
    attribute :>> massRequired = 2000[kg];
}
```

## Actor and Stakeholder Modeling

### Actor Parameters

Actors represent external entities necessary for requirement satisfaction:

```sysml
requirement def BrakingRequirement {
    subject vehicle : Vehicle;
    actor environment : 'Driving Environment';
    // Assumed and required constraints
}
```

### Stakeholder Parameters

Stakeholders represent entities with concerns about the requirement:

```sysml
requirement def BrakingRequirement {
    subject vehicle : Vehicle;
    stakeholder driver : Person;
    // Constraints related to driver concerns
}
```

## Constraint Patterns

### Informal Text Constraints

Use documentation comments for informal requirement statements:

```sysml
requirement def PerformanceRequirement {
    doc
    /*
     * The system shall respond to user requests within 2 seconds
     * under normal operating conditions.
     */
    // Formal constraints can supplement text
}
```

### Formal Constraint Expressions

Use mathematical expressions for precise specification:

```sysml
requirement def ResponseTime {
    attribute responseTime : TimeValue;
    attribute maxResponseTime : TimeValue;
    assume constraint { operatingConditions = 'normal' }
    require constraint { responseTime <= maxResponseTime }
}
```

### Reference Subsetting

Reference existing constraints using subsetting relationships:

```sysml
constraint massIsPositive {
    attribute mass : MassValue;
    mass > 0[kg];
}

requirement def MaximumMass {
    attribute massActual : MassValue;
    attribute massRequired : MassValue;
    assume massIsPositive {
        :>> mass = massRequired;
    }
}
```

## Hierarchical Decomposition

### Composite Requirements

Requirements can contain nested subrequirements:

```sysml
requirement def VehicleRequirementsGroup {
    subject vehicle : Vehicle;
    requirement driving : DrivingRequirement;
    requirement braking : BrakingRequirement;
    requirement engineRqts : EngineRequirementsGroup {
        subject engine = vehicle.engine;
    }
}
```

### Implicit Subject Binding

Subrequirements inherit subject from container when not explicitly declared:

```sysml
requirement def VehicleRequirements {
    subject vehicle : Vehicle;
    // These inherit 'vehicle' as subject
    requirement performance : PerformanceRequirement;
    requirement safety : SafetyRequirement;
}
```

## Concern Modeling

### Concern Definitions

Concerns represent stakeholder interests and can be framed by requirements:

```sysml
concern def SafetyConcern {
    subject system : System;
    stakeholder user : Person;
    attribute riskLevel : RiskValue;
    require constraint { riskLevel <= acceptableLevel }
}
```

### Framing Concerns

Requirements can frame stakeholder concerns:

```sysml
requirement def SafetyRequirement {
    subject vehicle : Vehicle;
    frame concern safety : SafetyConcern {
        // Automatic subject binding
        :>> riskLevel = SafetyRequirement::calculatedRisk;
    }
}
```

## Data Type Definitions

### Custom Data Types

Define specialized data types for requirement parameters:

```sysml
datatype MassValue specializes ScalarValues::Real;
datatype TimeValue specializes ScalarValues::Real;

datatype PerformanceMetric {
    feature responseTime : TimeValue;
    feature throughput : RateValue;
    feature accuracy : PercentageValue;
}
```

### Type Inheritance

Use specialization for type hierarchies:

```sysml
datatype IdNumber specializes ScalarValues::Integer;
datatype SerialNumber specializes IdNumber;
```

## Requirement Usage Patterns

### Template-Based Reuse

Create requirement templates for common patterns:

```sysml
requirement def BoundedValueTemplate {
    attribute actualValue : NumericalValue;
    attribute upperBound : NumericalValue;
    attribute lowerBound : NumericalValue;
    assume constraint { lowerBound <= upperBound }
    require constraint { actualValue >= lowerBound }
    require constraint { actualValue <= upperBound }
}
```

### Context-Specific Instances

Instantiate templates for specific contexts:

```sysml
requirement temperatureLimit : BoundedValueTemplate {
    subject component : ElectronicComponent;
    attribute :>> actualValue = component.temperature;
    attribute :>> upperBound = 85.0;  // Celsius
    attribute :>> lowerBound = -40.0; // Celsius
}
```

## Formal Expressions

### Mathematical Constraints

Use standard library types for mathematical expressions:

```sysml
requirement def PerformanceConstraint {
    attribute processingTime : ScalarValues::Real;
    attribute maxTime : ScalarValues::Real;
    require constraint { processingTime <= maxTime }
}
```

### Vector and Array Operations

Use collection types for complex data:

```sysml
requirement def DataIntegrity {
    attribute inputData : Collections::Array<ScalarValues::Real>;
    attribute outputData : Collections::Array<ScalarValues::Real>;
    require constraint {
        outputData[i] == inputData[i] for all i in 0..inputData.length-1
    }
}
```

## Quality Attributes

### Completeness

Ensure all stakeholder concerns are addressed:

```sysml
requirement def SystemCompleteness {
    subject system : System;
    frame concern functional : FunctionalConcern;
    frame concern performance : PerformanceConcern;
    frame concern security : SecurityConcern;
    // All framed concerns must be satisfied
}
```

### Consistency

Verify requirement consistency through constraint analysis:

```sysml
requirement def ConsistencyCheck {
    subject system : System;
    // Constraints that ensure no conflicts between requirements
}
```

## Traceability Patterns

### Requirement Relationships

Model relationships between requirements:

```sysml
requirement def DerivedRequirement {
    subject system : System;
    // Derived from higher-level requirements
    // Can reference source requirements
}
```

### Verification Links

Connect requirements to verification methods:

```sysml
requirement def TestableRequirement {
    subject component : Component;
    // Includes references to test procedures
    // Links to verification constraints
}
```

## Common Modeling Patterns

### Performance Requirements

```sysml
requirement def ResponseTimeRequirement {
    subject service : Service;
    attribute responseTime : TimeValue;
    attribute maxResponseTime : TimeValue;
    assume constraint { loadCondition = 'normal' }
    require constraint { responseTime <= maxResponseTime }
}
```

### Safety Requirements

```sysml
requirement def SafetyRequirement {
    subject system : SafetyCriticalSystem;
    attribute riskLevel : RiskValue;
    attribute acceptableRisk : RiskValue;
    require constraint { riskLevel <= acceptableRisk }
}
```

### Interface Requirements

```sysml
requirement def InterfaceRequirement {
    subject interface : SystemInterface;
    attribute dataFormat : DataFormatType;
    attribute protocol : ProtocolType;
    require constraint { interface.conformsTo(standard) }
}
```

## Best Practices

### Naming Conventions

- Use descriptive names for requirement definitions
- Follow consistent naming patterns
- Include requirement IDs for traceability

### Documentation Standards

- Provide comprehensive doc comments
- Include rationale for complex constraints
- Document assumptions explicitly

### Modular Design

- Create reusable requirement templates
- Use hierarchical decomposition
- Maintain clear separation of concerns

## Integration with Textual Requirements

### Mapping Text to Model

Convert textual requirements to formal models:

**Textual:** "The system shall process 1000 transactions per second"

**SysML v2:**
```sysml
requirement def TransactionRate {
    subject system : TransactionSystem;
    attribute transactionRate : RateValue;
    attribute minRate : RateValue;
    require constraint { transactionRate >= minRate }
}

requirement systemTransactionRate : TransactionRate {
    subject system : OurSystem;
    attribute :>> minRate = 1000; // transactions per second
}
```

### Maintaining Consistency

- Ensure model reflects textual requirements
- Validate model against stakeholder needs
- Update both representations simultaneously

## Validation and Verification

### Model Checking

- Verify constraint satisfiability
- Check for requirement conflicts
- Validate type consistency

### Traceability Verification

- Ensure all stakeholder concerns are addressed
- Verify requirement decomposition completeness
- Validate verification method coverage

## Common Challenges

### Over-Specification

**Problem:** Including implementation details in requirements
**Solution:** Focus on what, not how; use abstraction

### Under-Specification

**Problem:** Vague requirements that lack precision
**Solution:** Use formal constraints and measurable criteria

### Consistency Issues

**Problem:** Conflicting requirements or constraints
**Solution:** Use model checking tools and peer reviews

## Tools and Environment

### Modeling Tools

- SysML v2 compliant modeling environments
- Constraint solvers for verification
- Traceability management systems

### Library Usage

- Leverage standard libraries (ScalarValues, Collections)
- Create domain-specific type libraries
- Reuse established constraint patterns

## Next Steps

After mastering SysML v2 modeling:
- **[Requirements Writing](../requirements-analysis/requirements-writing.md)** - Review textual requirements standards
- **[Workflow Integration](../requirements-analysis/workflow-integration.md)** - Understand end-to-end process
- **[Examples](../requirements-analysis/examples.md)** - See complete modeling examples