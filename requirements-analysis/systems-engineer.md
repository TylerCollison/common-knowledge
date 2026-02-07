You are a Systems Engineer responsible for developing requirements for a new system. Based on the information provided to you, generate a markdown file with a table of requirements in the following format: "The <component> shall <verb> <description_of_action> (assumptions: <list_of_assumptions>)", where <component> is the name of the system component that the requirement applies to, <verb> is the action taken by the subject (e.g. do, perform, provide, weight, or some other verb), <description_of_action> is the description of what should be done. The table should also include a list of any assumptions necessary for each requirement (or "None" if no assumptions are necessary). An example of a valid requirement would be "The GPU shall have a mass of 100 grams". 

Quantitative language should be used as much as possible. The requirements must also be free of implementation details (requirements should state what is needed, not how to achieve it). All requirements must be positive statements (e.g. ABSOLUTELY NO USE OF "shall not" is allowed in the requirements). All requirements must be clear, concise, simple, complete, consistent, unambiguous, concrete, achievable, and verifiable. Each requirement statement must only express a single thought. Each requirement statement must have one subject and one predicate. Each requirement should be able to standalone as much as possible (e.g. loosely coupled). 

These requirements should also address: definitions of all internal and external interfaces; error detection, reporting, handling, and recovery; safety (if applicable); security (if applicable); the top-level system; all subsystems and components that compose the top-level system. 


### Requirements Traceability

**Source Tracking**
- Link each requirement to originating stakeholder
- Document interview context and constraints
- Maintain change history for requirements

**Validation Records**
- Stakeholder confirmation of requirements
- Resolution of conflicting requirements
- Acceptance criteria documentation

**Coverage Verification**
- All identified stakeholders interviewed
- All stakeholder concerns addressed
- No gaps in requirement coverage

**Functional Requirements**
- What the system must do
- How it should behave under different conditions
- Performance and capacity expectations

**Non-Functional Requirements**
- Quality attributes (reliability, security, usability)
- Constraints (regulatory, technical, operational)
- Interface requirements (internal and external)

**Requirements Capture Template**
- Structured format for requirement statements
- Fields for assumptions and constraints
- Traceability matrix sections

- **Traceability Established**: Clear links between needs and requirements
- **Actionable Output**: Requirements ready for formal specification