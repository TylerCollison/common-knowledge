# Requirements Analysis Examples

## Overview

This document provides comprehensive examples demonstrating the complete requirements analysis workflow. Each example shows how to apply the techniques from stakeholder analysis through requirements writing to SysML modeling.

## Case Study: Autonomous Vehicle System

### Stakeholder Analysis Example

#### Stakeholder Identification

**Primary Stakeholders:**
- Vehicle Owner (User)
- Passenger (User)
- Regulatory Authority (Government)
- Insurance Company (Business)
- Maintenance Team (Operations)
- Development Team (Engineering)

**Interview Planning**

**Vehicle Owner Interview Questions:**
- What are your primary safety concerns?
- What level of autonomy do you expect?
- How should the system handle emergency situations?
- What maintenance responsibilities do you expect?

**Regulatory Authority Questions:**
- What compliance standards must be met?
- What certification processes are required?
- What reporting and monitoring is needed?
- What are the liability requirements?

#### Needs Documentation

**Vehicle Owner Needs:**
- "I need the vehicle to be safer than human driving"
- "I want to be able to override autonomous control when needed"
- "The system should handle common driving scenarios automatically"
- "I need clear indicators of system status and capabilities"

### Requirements Writing Example

#### Functional Requirements

```markdown
## Requirement: Obstacle Detection Distance

**Requirement ID:** AV-FUNC-001
**Objective ID:** AV-OBJ-001
**Statement:** "The autonomous driving system shall detect obstacles within 100 meters"
**Assumptions:** Standard weather conditions, properly functioning sensors
**Verification Method:** Controlled obstacle detection testing
**Priority:** High
**Source:** Vehicle Owner Interview

### Success Criteria
- [ ] Obstacle detection within 100 meters for 99% of test scenarios
- [ ] System maintains detection accuracy under varying lighting conditions
- [ ] False positive rate less than 1%

### Constraints
- Must work with existing sensor hardware
- Cannot exceed vehicle power budget

### Assumptions
- Standard weather conditions
- Properly functioning sensors
- Clear line of sight

### Related Requirements
- AV-PERF-001 (Detection accuracy)
- AV-SAF-001 (Safety system integration)

---

## Requirement: Manual Override Response Time

**Requirement ID:** AV-FUNC-002
**Objective ID:** AV-OBJ-002
**Statement:** "The system shall provide manual override capability with less than 1 second response time"
**Assumptions:** Driver is alert and capable of taking control
**Verification Method:** Response time testing with human subjects
**Priority:** High
**Source:** Safety stakeholder concerns

### Success Criteria
- [ ] Override activation within 1 second for 95% of test cases
- [ ] System transitions smoothly between autonomous and manual modes
- [ ] No data loss during mode transition

### Constraints
- Must maintain vehicle stability during transition
- Cannot compromise safety systems

### Assumptions
- Driver is alert and capable
- Manual controls are functional
- Emergency procedures are followed

### Related Requirements
- AV-SAF-002 (Emergency override procedures)
- AV-INT-001 (Human-machine interface)
```

#### Non-Functional Requirements

```markdown
## Requirement: Obstacle Detection Accuracy

**Requirement ID:** AV-PERF-001
**Objective ID:** AV-OBJ-003
**Statement:** "The obstacle detection system shall achieve 99.9% accuracy in daylight conditions"
**Assumptions:** Standard road markings, clear weather
**Verification Method:** Statistical analysis of detection performance
**Priority:** High
**Source:** Regulatory compliance requirements

### Success Criteria
- [ ] 99.9% detection accuracy in daylight conditions
- [ ] Performance maintained across various obstacle types
- [ ] Consistent performance across different road surfaces

### Constraints
- Must work within computational budget
- Cannot exceed sensor limitations

### Assumptions
- Standard road markings
- Clear weather conditions
- Adequate sensor coverage

### Related Requirements
- AV-FUNC-001 (Obstacle detection range)
- AV-SAF-003 (Collision avoidance)

---

## Requirement: Control System Encryption

**Requirement ID:** AV-SEC-001
**Objective ID:** AV-OBJ-004
**Statement:** "The vehicle control system shall authenticate commands with 256-bit encryption"
**Assumptions:** Standard cryptographic protocols available
**Verification Method:** Security penetration testing
**Priority:** Medium
**Source:** Cybersecurity assessment

### Success Criteria
- [ ] All commands authenticated with 256-bit encryption
- [ ] No unauthorized command execution
- [ ] Secure key management implemented

### Constraints
- Must comply with automotive security standards
- Cannot introduce significant latency

### Assumptions
- Standard cryptographic protocols available
- Secure hardware components
- Proper key management procedures

### Related Requirements
- AV-PERF-002 (System performance)
- AV-INT-002 (External interface security)
```

### SysML Modeling Example

#### Requirement Definitions

```sysml
requirement def ObstacleDetection {
    subject detectionSystem : SensorSystem;
    attribute detectionRange : DistanceValue;
    attribute detectionAccuracy : PercentageValue;
    assume constraint { weatherConditions = 'clear' }
    require constraint { detectionRange >= 100[m] }
    require constraint { detectionAccuracy >= 99.9[%] }
}

requirement def ManualOverride {
    subject controlSystem : VehicleControl;
    attribute responseTime : TimeValue;
    attribute maxResponseTime : TimeValue;
    require constraint { responseTime <= maxResponseTime }
}
```

#### Requirement Usage

```sysml
requirement avObstacleDetection : ObstacleDetection {
    subject system : AutonomousVehicle;
    attribute :>> detectionRange = 100[m];
    attribute :>> detectionAccuracy = 99.9[%];
}

requirement avManualOverride : ManualOverride {
    subject system : AutonomousVehicle;
    attribute :>> maxResponseTime = 1[s];
}
```

#### Concern Modeling

```sysml
concern def SafetyConcern {
    subject vehicle : AutonomousVehicle;
    stakeholder passenger : Person;
    attribute riskLevel : RiskValue;
    require constraint { riskLevel <= acceptableRiskLevel }
}

requirement def SafetyRequirements {
    subject vehicle : AutonomousVehicle;
    frame concern safety : SafetyConcern;
    // Additional safety constraints
}
```

## Case Study: E-Commerce Platform

### Stakeholder Analysis

#### Stakeholder Categories

**Business Stakeholders:**
- Customers (Primary Users)
- Merchants (Sellers)
- Payment Processors (Financial)
- Logistics Partners (Shipping)
- Customer Support (Service)

**Technical Stakeholders:**
- Development Team (Implementation)
- Operations Team (Infrastructure)
- Security Team (Protection)
- QA Team (Validation)

#### Interview Highlights

**Customer Needs:**
- "I want fast and reliable checkout"
- "The site should remember my preferences"
- "I need clear shipping cost information"
- "Returns should be easy to process"

**Merchant Needs:**
- "Easy product listing and management"
- "Real-time inventory tracking"
- "Comprehensive sales reporting"
- "Secure payment processing"

### Requirements Examples

#### Performance Requirements

```markdown
## Requirement: Search Response Time

**Requirement ID:** EC-PERF-001
**Objective ID:** EC-OBJ-001
**Statement:** "The product search shall return results within 500 milliseconds for catalog sizes up to 1 million products"
**Assumptions:** Standard server load, optimized database indexes
**Verification Method:** Load testing with simulated user queries
**Priority:** High
**Source:** Customer experience requirements

### Success Criteria
- [ ] Search results returned within 500ms for 95% of queries
- [ ] Performance maintained under 100 concurrent users
- [ ] Scalable to 10 million products

### Constraints
- Must work with existing database infrastructure
- Cannot require complete system redesign

### Assumptions
- Standard server load conditions
- Optimized database indexes
- Normal network latency

### Related Requirements
- EC-SCAL-001 (System scalability)
- EC-INT-001 (Database interface)

---

## Requirement: Checkout Process Speed

**Requirement ID:** EC-PERF-002
**Objective ID:** EC-OBJ-002
**Statement:** "The checkout process shall complete within 30 seconds for returning customers"
**Assumptions:** Customer payment information on file, standard network conditions
**Verification Method:** User acceptance testing with timed scenarios
**Priority:** High
**Source:** Business conversion optimization

### Success Criteria
- [ ] Checkout completion within 30 seconds for 98% of transactions
- [ ] Process maintains security throughout
- [ ] User experience remains positive

### Constraints
- Must maintain payment security standards
- Cannot compromise user data privacy

### Assumptions
- Customer payment information on file
- Standard network conditions
- Valid payment methods available

### Related Requirements
- EC-SEC-001 (Payment security)
- EC-USR-001 (User experience)
```

#### Security Requirements

```markdown
## Requirement: Payment System Encryption

**Requirement ID:** EC-SEC-001
**Objective ID:** EC-OBJ-003
**Statement:** "The payment system shall encrypt all transaction data using TLS 1.3"
**Assumptions:** Modern browser support, valid SSL certificates
**Verification Method:** Security audit and penetration testing
**Priority:** Critical
**Source:** Payment card industry compliance

### Success Criteria
- [ ] All transaction data encrypted with TLS 1.3
- [ ] No sensitive data transmitted in clear text
- [ ] Compliance with PCI DSS standards

### Constraints
- Must support legacy systems where necessary
- Cannot break existing payment integrations

### Assumptions
- Modern browser support
- Valid SSL certificates
- Secure network infrastructure

### Related Requirements
- EC-PERF-002 (Checkout performance)
- EC-LEG-001 (Legal compliance)

---

## Requirement: Multi-Factor Authentication

**Requirement ID:** EC-SEC-002
**Objective ID:** EC-OBJ-004
**Statement:** "User authentication shall require multi-factor verification for administrative access"
**Assumptions:** Admin users have access to secondary authentication devices
**Verification Method:** Authentication workflow testing
**Priority:** High
**Source:** Security best practices

### Success Criteria
- [ ] Multi-factor authentication required for all admin access
- [ ] Authentication tokens expire after 15 minutes
- [ ] Failed login attempts trigger security protocols

### Constraints
- Must be user-friendly for administrators
- Cannot compromise system availability

### Assumptions
- Admin users have secondary devices
- Secure authentication infrastructure
- Proper user training

### Related Requirements
- EC-ACC-001 (Access control)
- EC-AUD-001 (Audit logging)
```

### SysML Modeling Examples

#### E-Commerce Requirement Definitions

```sysml
requirement def SearchPerformance {
    subject searchEngine : SearchSystem;
    attribute responseTime : TimeValue;
    attribute catalogSize : Integer;
    attribute maxResponseTime : TimeValue;
    assume constraint { catalogSize <= 1000000 }
    require constraint { responseTime <= maxResponseTime }
}

requirement def TransactionSecurity {
    subject paymentSystem : PaymentProcessor;
    attribute encryptionProtocol : ProtocolType;
    attribute minProtocolVersion : VersionValue;
    require constraint { encryptionProtocol >= minProtocolVersion }
}
```

#### Composite Requirements

```sysml
requirement def ECommercePlatform {
    subject platform : ECommerceSystem;
    requirement search : SearchPerformance;
    requirement payment : TransactionSecurity;
    requirement inventory : InventoryManagement;
    requirement shipping : LogisticsIntegration;
}
```

## Templates and Patterns

### Standard Requirement Template

```markdown
## Requirement: [Brief descriptive title]

**Requirement ID:** [PROJECT]-[CATEGORY]-[NUMBER]
**Objective ID:** [OBJECTIVE-ID]
**Statement:** "The [COMPONENT] shall [ACTION] [DESCRIPTION]"
**Assumptions:** [LIST OF ASSUMPTIONS OR "NONE"]
**Verification Method:** [TESTING APPROACH]
**Priority:** [HIGH/MEDIUM/LOW]
**Source:** [STAKEHOLDER OR DOCUMENT]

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

### Interview Template

```markdown
# Stakeholder Interview: [STAKEHOLDER NAME]
**Date:** [INTERVIEW DATE]
**Participants:** [NAMES AND ROLES]

## Background
[CONTEXT AND OBJECTIVES]

## Key Questions and Responses
1. **Question:** [QUESTION]
   **Response:** [STAKEHOLDER RESPONSE]
   **Follow-up:** [ADDITIONAL QUESTIONS]

## Identified Needs
- [NEED 1]
- [NEED 2]
- [NEED 3]

## Constraints and Assumptions
- [CONSTRAINT 1]
- [CONSTRAINT 2]

## Next Steps
[ACTION ITEMS AND FOLLOW-UP]
```

### SysML Template

```sysml
requirement def [RequirementName] {
    subject [SubjectName] : [SubjectType];
    [actor|stakeholder] [ParameterName] : [ParameterType];
    attribute [AttributeName] : [AttributeType];

    assume constraint {
        // Assumed conditions
    }

    require constraint {
        // Required conditions
    }

    doc /*
     * Informal requirement description
     */
}
```

## Common Mistakes and Solutions

### Mistake: Vague Requirements

**Problem:** "The system should be user-friendly"
**Solution:** "The user interface shall provide context-sensitive help with average response time under 2 seconds"

### Mistake: Implementation Details

**Problem:** "Use React components for the frontend"
**Solution:** "The user interface shall support dynamic content updates without page refresh"

### Mistake: Negative Statements

**Problem:** "The system shall not crash"
**Solution:** "The system shall maintain availability of 99.9% during normal operation"

### Mistake: Multiple Requirements Combined

**Problem:** "The database shall be fast and reliable"
**Solution:**
- "The database shall respond to queries within 100 milliseconds"
- "The database shall maintain data integrity with 99.99% reliability"

## Advanced Patterns

### Performance with Conditions

```sysml
requirement def ConditionalPerformance {
    subject system : TargetSystem;
    attribute performanceLevel : PerformanceValue;
    attribute condition : ConditionType;
    attribute requiredPerformance : PerformanceValue;

    assume constraint { condition = 'normal' }
    require constraint { performanceLevel >= requiredPerformance }

    assume constraint { condition = 'degraded' }
    require constraint { performanceLevel >= degradedPerformance }
}
```

### Interface Requirements with Validation

```sysml
requirement def DataInterface {
    subject interface : SystemInterface;
    attribute dataFormat : DataFormatType;
    attribute validationRules : ValidationType;

    require constraint {
        interface.conformsTo(standardFormat)
    }
    require constraint {
        interface.validate(dataFormat, validationRules)
    }
}
```

## Verification Examples

### Functional Testing

**Requirement:** "The authentication system shall verify credentials within 2 seconds"
**Test Procedure:**
1. Create test user accounts with valid credentials
2. Measure authentication response time
3. Repeat under varying load conditions
4. Verify response time ≤ 2 seconds

### Performance Testing

**Requirement:** "The search system shall handle 1000 concurrent users"
**Test Procedure:**
1. Simulate 1000 concurrent search requests
2. Monitor system resource usage
3. Verify all requests complete successfully
4. Check response times meet criteria

### Security Testing

**Requirement:** "User data shall be encrypted in transit"
**Test Procedure:**
1. Use network sniffing tools to capture traffic
2. Verify encrypted payloads
3. Attempt man-in-the-middle attacks
4. Confirm data remains protected

## Integration Examples

### End-to-End Workflow

**Scenario:** New feature requirement from stakeholder interview

1. **Stakeholder Analysis:** Interview product manager about new search feature
2. **Requirements Writing:** Convert needs to formal requirements
3. **SysML Modeling:** Create requirement definitions and constraints
4. **Validation:** Verify requirements with stakeholders and technical team
5. **Implementation:** Develop feature based on validated requirements

### Change Management

**Scenario:** Requirement change request

1. **Impact Analysis:** Assess effect on existing requirements
2. **Stakeholder Notification:** Inform affected parties
3. **Model Update:** Modify SysML requirements
4. **Validation:** Verify changes maintain consistency
5. **Documentation:** Update all related documentation

## Best Practices Summary

### Do's
- Use quantitative, measurable language
- Maintain positive statements only
- Ensure each requirement stands alone
- Document assumptions explicitly
- Establish clear verification methods

### Don'ts
- Avoid implementation details
- Don't use negative constructions
- Don't combine multiple requirements
- Avoid vague or subjective terms
- Don't skip stakeholder validation