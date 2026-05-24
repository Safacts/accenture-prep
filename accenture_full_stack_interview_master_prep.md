# Accenture Full Stack Engineer Interview Master Preparation Document

## Deep-Dive Preparation for SAP MDG + Full Stack + Enterprise Problem Solving

## Tailored to Your Resume and This Role

This document is your **deep study handbook**.  
The purpose of this file is different from [`accenture_full_stack_interview_guide.md`](accenture_full_stack_interview_guide.md):

- [`accenture_full_stack_interview_guide.md`](accenture_full_stack_interview_guide.md) = strategy, likely questions, resume positioning, 1-week plan
- [`accenture_full_stack_interview_master_prep.md`](accenture_full_stack_interview_master_prep.md) = deeper conceptual knowledge, detailed explanations, examples, mental models, and answer frameworks

This file is intended to help you speak with **depth, clarity, and confidence**.

---

# 1. First principle: what the role actually is

The title says **Full Stack Engineer**, but the job description tells a more specific story.

The actual role is likely a combination of:

- enterprise application engineering
- SAP Master Data Governance (MDG) understanding
- process and workflow thinking
- backend and data reasoning
- integration thinking
- stakeholder collaboration
- business function support

This means the interviewer may not treat "full stack" in the usual startup sense of:

- React
- Node
- MongoDB
- fast feature shipping

Instead, they may think in terms of:

- end-to-end business feature ownership
- data quality
- enterprise validation flows
- workflow approvals
- business process optimization
- system integration
- auditability
- governance

That is why your preparation should be split into two broad layers:

## Layer A: Enterprise + SAP MDG layer

You need to understand:

- master data
- governance
- workflows
- change control
- validations
- approvals
- business process impact

## Layer B: Engineering layer

You need to understand:

- API design
- backend systems
- databases
- validations
- security
- integrations
- deployment thinking
- debugging
- system design

The strongest interview performance will come when you can connect both layers.

---

# 2. The exact position you should take in the interview

Your background is strong, but not SAP-native.  
That is not automatically a problem. It only becomes a problem if you present yourself poorly.

## 2.1 Weak framing to avoid

Do not frame yourself as:

- "I only vibecoded"
- "I don’t really know anything deeply"
- "I haven’t done SAP so I’m probably weak"
- "I just built projects with AI help"

Even if you feel this emotionally, saying it destroys interviewer confidence.

## 2.2 Strong framing to use

Frame yourself as:

- backend-focused engineer with production ownership
- someone who has built workflow-heavy systems
- someone comfortable with APIs, data, and infrastructure
- someone who understands the value of governed systems
- someone actively closing the SAP MDG knowledge gap
- someone able to learn domain-heavy systems fast

## 2.3 Best high-level identity statement

"I come from a strong backend and production systems background, and I’m especially comfortable with APIs, workflows, data systems, and infrastructure ownership. What makes this role interesting to me is that SAP MDG adds business-critical governance and enterprise process control on top of those engineering foundations."

That sentence is strategically very strong.

---

# 3. Deep understanding of master data

This section is foundational. If your understanding of master data is shallow, your MDG answers will also be shallow.

## 3.1 What is master data?

Master data is the core business data that defines the key entities an organization operates on.

Examples:

- customers
- suppliers/vendors
- products/materials
- business partners
- plants
- cost centers
- GL accounts
- employees in some business contexts

Master data is different from transactional data.

### Transactional data examples

- sales orders
- invoices
- purchase orders
- goods receipts
- payments
- shipment records

### Relationship between master data and transaction data

Master data provides the stable reference entities.  
Transactional data captures business events involving those entities.

Example:

- Customer = master data
- Sales order for that customer = transactional data

Example:

- Supplier = master data
- Purchase order to that supplier = transactional data

Example:

- Material = master data
- Goods movement of that material = transactional data

## 3.2 Why master data matters so much

If master data is incorrect, the impact is huge because it affects multiple processes.

### Example: wrong customer master

- wrong billing address
- invoice issues
- tax issues
- delivery issues
- reporting inconsistencies

### Example: wrong supplier master

- payment failures
- procurement delays
- compliance problems
- duplicate vendor payments risk

### Example: wrong material master

- inventory mismatches
- procurement problems
- manufacturing planning errors
- incorrect costing

This is why master data is not treated as casual editable data in large companies.

## 3.3 Characteristics of master data

Master data is generally:

- relatively stable compared to transactions
- shared across business functions
- reused many times
- business-critical
- quality-sensitive
- often connected to compliance and audit concerns

## 3.4 Why master data becomes messy in organizations

Interviewers may like this reasoning.

Common reasons:

- many systems managing the same data
- duplicate creation by different teams
- inconsistent naming conventions
- missing validation rules
- urgent direct updates without governance
- mergers/acquisitions
- incomplete ownership
- poor stewardship
- no central approval process

This leads naturally to SAP MDG.

---

# 4. Deep understanding of SAP MDG

## 4.1 What SAP MDG really is

SAP Master Data Governance is not just a data entry tool.  
It is a **governance system** for master data.

It sits at the intersection of:

- business rules
- data quality
- workflow
- approvals
- data stewardship
- enterprise consistency
- integration

### Best conceptual definition

SAP MDG is an enterprise platform that controls how critical master data is created, changed, validated, approved, activated, and distributed.

## 4.2 What problem SAP MDG solves

Without MDG:

- data gets created in different places
- duplicate records appear
- approvals may be skipped
- no clear audit trail exists
- different systems become inconsistent
- business users lose trust in data

With MDG:

- there is a governed process
- ownership becomes clear
- changes are validated
- approvals are documented
- data quality improves
- downstream consistency improves

## 4.3 Key value of MDG in one sentence

MDG introduces control and quality into business-critical master data management.

---

# 5. SAP MDG domains in depth

You should know the common domains and their business meaning.

## 5.1 Customer domain

Customer master data includes:

- name
- billing/shipping details
- tax information
- payment terms
- contact details
- sales area data
- company code data

Why it matters:

- sales
- invoicing
- tax reporting
- logistics
- collections

## 5.2 Supplier/Vendor domain

Supplier master data includes:

- vendor identity
- banking/payment details
- tax details
- procurement-related attributes
- organizational assignments

Why it matters:

- procurement
- vendor payments
- compliance
- sourcing operations

## 5.3 Material domain

Material master data includes:

- material type
- unit of measure
- procurement settings
- storage attributes
- accounting/costing fields
- plant/storage-specific views

Why it matters:

- procurement
- manufacturing
- inventory
- costing
- logistics

## 5.4 Business Partner domain

Business Partner is a broader concept in SAP, often unifying business entities that may act in multiple roles.

Why it matters:

- a single entity may function as customer, vendor, or other relationship types
- centralized management becomes easier
- redundancy reduces

## 5.5 Finance domain

Financial master data may include:

- GL accounts
- cost centers
- profit centers
- other finance-related reference objects

---

# 6. Core SAP MDG objects and concepts

This section is critical. These are the terms you must speak fluently.

## 6.1 Data model

A data model defines:

- entities
- attributes
- relationships
- business structure of governed data

### Example

For supplier data, the model may include:

- supplier identity
- address data
- tax data
- company code data
- purchasing organization data

### Interview insight

If asked what a data model is, do not overcomplicate it:
"A data model defines the structure and relationships of the master data being governed."

## 6.2 Change Request

A change request is the controlled unit of work used for data creation or change.

It usually includes:

- request metadata
- the proposed data change
- status
- workflow state
- approver interactions
- validation results

### Why this matters

This is one of the main mechanisms that turns ordinary CRUD into governed enterprise processing.

## 6.3 Change Request Type

A change request type determines:

- what kind of data change is being requested
- what workflow should be triggered
- what validations apply
- what actions are allowed

Examples:

- create supplier
- change customer
- extend material to plant
- block vendor

## 6.4 Staging area

The staging area is where proposed data changes live before activation.

Think of it as:

- controlled working state
- governance space
- reviewable state before becoming operational

## 6.5 Active area

The active area is where approved data becomes final and available for use in business operations.

Think of it as:

- trusted production state
- approved master data state

## 6.6 Activation

Activation is the step where approved staged data becomes active master data.

This is important because:

- not all entered data should become operational immediately
- approval and validation should happen first

## 6.7 Workflow

Workflow controls:

- who reviews the request
- who approves it
- in what sequence
- what happens on rejection/rework/escalation

## 6.8 Validation

Validation means checking if data is:

- complete
- correctly formatted
- logically consistent
- aligned with business rules

Examples:

- country must be provided
- tax ID must match format
- payment terms cannot be blank
- material type and valuation class combination must be valid

## 6.9 Derivation

Derivation means calculating or auto-populating values based on logic.

Examples:

- if company code = X, default payment method = Y
- if country = India, tax region defaults based on state
- if material type = raw material, certain fields derive automatically

## 6.10 Duplicate check

Duplicate checks help identify whether the master data already exists in some similar form.

Possible comparison points:

- legal name
- email
- phone
- tax ID
- address
- business partner attributes

## 6.11 Replication

Replication means distributing approved master data to other systems.

This is essential because master data often serves many applications.

Possible targets:

- S/4HANA
- ECC
- CRM
- SRM
- external systems

---

# 7. Workflow thinking in SAP MDG

This section is deeply important because your own background already aligns with workflow-heavy systems.

## 7.1 Why workflow exists

Workflow exists because important business data should not be modified without review.

It helps enforce:

- ownership
- accountability
- consistency
- control
- auditability

## 7.2 Basic workflow lifecycle

1. requester submits change
2. system performs initial checks
3. reviewers/stewards inspect
4. approver accepts or rejects
5. data is activated if approved
6. optionally replicated

## 7.3 Typical workflow states

- Draft
- Submitted
- Under Review
- Approved
- Rejected
- Sent for Rework
- Activated
- Closed

## 7.4 Good workflow design principles

If asked about workflow design, discuss:

- no unnecessary steps
- clear role ownership
- strong but not excessive controls
- escalations for stuck items
- SLA awareness
- transparent status visibility
- auditability

## 7.5 Common workflow problems

- too many approval layers
- unclear ownership
- slow response times
- unnecessary manual review
- poor exception handling
- lack of rework clarity

## 7.6 Your advantage here

You have already worked on:

- request/approval workflow in DBaaS
- escalation pipelines
- teacher/parent/admin workflow logic
- autonomous agentic workflows with business action sequences

Use that as conceptual grounding.

---

# 8. Data quality in enterprise systems

This is a topic you should speak about with maturity.

## 8.1 What is data quality?

Data quality means data is fit for business use.

Core dimensions:

- completeness
- accuracy
- consistency
- validity
- uniqueness
- timeliness

## 8.2 What poor data quality causes

- rework
- incorrect decisions
- duplicate payments
- failed shipments
- incorrect reports
- delayed operations
- loss of trust in systems

## 8.3 How MDG improves data quality

- controlled creation/change
- validations
- derivations
- duplicate checks
- approvals
- audit trails
- stewardship processes

## 8.4 How engineers improve data quality

As an engineer, you can say data quality is improved through:

- input validation
- schema enforcement
- constraints
- controlled workflows
- error messaging
- deduplication logic
- clean integrations
- monitoring

---

# 9. BRF+ in deeper detail

You may not need implementation depth, but you need conceptual confidence.

## 9.1 What BRF+ is

BRF+ is SAP’s Business Rule Framework.

It is used to define rules for:

- validations
- derivations
- decisions
- routing logic in some contexts

## 9.2 Why BRF+ is useful

It separates business rule logic from deeply hardcoded application logic.

Benefits:

- easier maintenance
- more business-driven logic control
- more transparency
- more flexibility

## 9.3 Examples of BRF+ style use cases

- if supplier country = US, tax classification X applies
- if payment terms missing, reject request
- if material belongs to category Y, derive procurement type Z
- if change request exceeds a risk threshold, escalate for higher approval

## 9.4 Interview-safe way to answer

"BRF+ is used to model business rules such as validations and derivations, so that governance logic can be managed in a more structured and configurable way."

---

# 10. Duplicate management in depth

## 10.1 Why duplicates are dangerous

Duplicates create:

- redundant vendors/customers
- reporting distortion
- payment risks
- service confusion
- procurement confusion
- poor downstream matching

## 10.2 Why duplicates happen

- user doesn’t search properly
- slightly different naming
- no unique identifier
- weak duplicate-check logic
- multiple systems creating records independently

## 10.3 How duplicate prevention works conceptually

Before creating a new record:

- compare against known fields
- search similar records
- use business rules or scoring
- flag likely duplicates
- require review before allowing creation

## 10.4 Strong answer

"Duplicate management is important because master data errors propagate widely. In governed systems, duplicate checks reduce risk before data enters the active business landscape."

---

# 11. Replication and integration

Since the job is end-to-end and enterprise-focused, this matters.

## 11.1 Why replication exists

A company rarely has only one system using the data.

Approved master data may need to reach:

- ERP
- CRM
- procurement systems
- reporting systems
- external partner systems

## 11.2 Risks in replication

- field mapping mismatches
- missing mandatory fields
- integration errors
- timing issues
- inconsistent target structures

## 11.3 What interviewers want to hear

They want to know that you understand:

- data rarely stays in one place
- integration reliability matters
- mapping and validation matter
- downstream consistency matters

## 11.4 How this maps to your background

You have built many APIs and microservices.  
So you can relate replication/integration to:

- service-to-service communication
- payload validation
- data contracts
- synchronization logic
- failure handling

---

# 12. SAP MDG technical ecosystem awareness

Even if you don’t have deep implementation experience, know the names and roles.

## 12.1 ABAP

SAP’s programming language used widely in backend logic, enhancements, and enterprise processing.

You should know that ABAP may be involved in:

- enhancements
- data processing logic
- BADI implementations
- backend service behavior

## 12.2 BADI

Business Add-In used to enhance standard SAP behavior.

Use cases:

- custom validation
- derivation
- workflow customization
- business logic extension

## 12.3 FPM / UI concepts

SAP MDG often involves enterprise UI frameworks and feeder logic.

You do not need deep UI framework mastery for the interview unless they go very SAP-technical, but you should know:

- there is a structured UI layer
- forms and data-entry screens connect with backend logic and governance rules

## 12.4 Data model extensions

Organizations often extend standard data models to support custom business fields or requirements.

---

# 13. Enterprise full stack engineering for this role

Now we connect MDG with engineering.

## 13.1 What end-to-end engineering means here

End-to-end engineering in this role likely means:

- understanding business requirement
- designing data flow
- building/handling UI interactions
- supporting backend logic
- validations
- workflow behavior
- integration
- testing
- deployment/change support

## 13.2 This is not only about frontend coding

You may be asked about frontend, but the enterprise meaning of “full stack” here is broader:

- user experience
- data input quality
- backend processing
- approvals
- system behavior
- downstream effects

---

# 14. Frontend fundamentals you should know for this interview

Since you are backend-heavy, focus on conceptual clarity rather than pretending frontend depth you do not have.

## 14.1 What frontend is responsible for

- collecting user input
- presenting system status
- enforcing UX-level validations
- making APIs usable
- guiding correct user behavior
- reducing input errors

## 14.2 Important frontend topics

- forms
- validation
- state
- API calls
- loading states
- error states
- success confirmation
- accessibility basics
- role-based UI behavior

## 14.3 Client-side vs server-side validation

Client-side validation:

- immediate user feedback
- better user experience
- reduces avoidable bad requests

Server-side validation:

- mandatory for real correctness
- cannot trust the client
- ensures business rule enforcement

Strong answer:
"Frontend validation improves user experience, but backend validation is the real enforcement point for security and data integrity."

## 14.4 Good enterprise form design

A good enterprise form should:

- minimize user confusion
- clearly mark mandatory fields
- provide helpful validation messages
- use logical grouping
- reduce redundant input
- show approval/status information clearly

---

# 15. Backend engineering fundamentals you must master

This is one of your strongest areas. Make sure your answers sound structured, not casual.

## 15.1 What backend does

- receives requests
- validates input
- applies business logic
- interacts with data storage
- triggers workflows
- integrates with other systems
- returns results
- logs important events

## 15.2 Good backend design principles

- separation of concerns
- clear API contracts
- validation at the correct layer
- secure access control
- meaningful error responses
- traceable logs
- predictable behavior
- testability

## 15.3 Common backend layers

You may describe:

- controller / route layer
- service layer
- repository/data access layer
- integration layer
- auth/security layer

## 15.4 Why layering matters

- maintainability
- testability
- clearer responsibilities
- easier debugging
- easier future changes

---

# 16. REST API deep understanding

You have strong API experience, so make this one of your highest-confidence areas.

## 16.1 What REST is

REST is an architectural style for building stateless APIs around resources and standard HTTP semantics.

## 16.2 Common HTTP methods

- GET = retrieve
- POST = create
- PUT = replace/update full resource
- PATCH = partial update
- DELETE = remove

## 16.3 POST vs PUT vs PATCH

POST:

- usually create new resource
- server typically assigns identifier

PUT:

- full replacement/update semantics
- often idempotent

PATCH:

- partial update
- send only changed fields

## 16.4 Idempotency

An idempotent operation gives the same end result when repeated multiple times.

Why important:

- retries
- resilience
- workflow safety
- integration consistency

## 16.5 Good API design principles

- clear resource naming
- proper HTTP methods
- meaningful status codes
- structured error messages
- validation
- consistent response formats
- versioning strategy when needed

## 16.6 Status codes you should know

- 200 OK
- 201 Created
- 204 No Content
- 400 Bad Request
- 401 Unauthorized
- 403 Forbidden
- 404 Not Found
- 409 Conflict
- 422 Unprocessable Entity
- 500 Internal Server Error

## 16.7 Strong duplicate-data API thinking

If asked how to avoid duplicate record creation:

- validate input
- search existing records if appropriate
- enforce uniqueness constraints where valid
- use business dedup checks
- use conflict responses when needed
- avoid blind creates

---

# 17. Database concepts in depth

This is another area where you can perform strongly.

## 17.1 Why databases matter in enterprise systems

Databases are not just storage. They enforce:

- structure
- consistency
- integrity
- constraints
- transaction safety

## 17.2 Primary key

Uniquely identifies a row.

## 17.3 Foreign key

Creates a relationship between tables and helps maintain referential integrity.

## 17.4 Normalization

Normalization is organizing data to reduce redundancy and improve consistency.

Benefits:

- less duplication
- easier updates
- better integrity

Tradeoff:

- may require more joins
- sometimes denormalization helps reporting/performance

## 17.5 Indexing

Indexes help queries run faster by improving lookup efficiency.

Tradeoffs:

- more storage
- slower writes/updates
- need thoughtful use

## 17.6 Constraints

Important constraints:

- primary key
- foreign key
- unique
- not null
- check constraints

## 17.7 Transactions

A transaction groups operations so they either:

- all succeed
- or all fail together

Very important in:

- approvals
- multi-step writes
- financial operations
- data integrity-heavy systems

## 17.8 ACID

- Atomicity
- Consistency
- Isolation
- Durability

You should be able to explain each simply.

### Atomicity

All operations in the transaction succeed together or fail together.

### Consistency

The DB remains in a valid state before and after the transaction.

### Isolation

Concurrent transactions do not corrupt each other’s logic.

### Durability

Committed changes remain persistent even after failure.

---

# 18. Authentication and authorization

## 18.1 Authentication

Authentication = proving who the user is.

Examples:

- login credentials
- OIDC
- SSO
- tokens

## 18.2 Authorization

Authorization = deciding what the authenticated user is allowed to do.

Examples:

- can request data change
- can approve supplier record
- can only view, not edit

## 18.3 Why this matters in MDG

Master data governance is role-sensitive.  
Not everyone should be able to approve or activate critical data.

## 18.4 Role-based access control

Access is granted based on role.

Examples:

- requester
- reviewer
- approver
- admin
- steward

Since your resume includes OIDC and auth logic, this is an area where you can speak well.

---

# 19. Microservices and service architecture

Because your resume includes microservices, expect questions here.

## 19.1 What is a microservice?

A microservice is a small, independently deployable service focused on a specific business capability.

## 19.2 Why use microservices?

- separation of concerns
- independent deployment
- team ownership
- scalability by service
- fault isolation

## 19.3 Tradeoffs of microservices

- operational complexity
- monitoring becomes harder
- distributed failure handling
- API contract management
- debugging across services
- deployment orchestration

## 19.4 When not to use microservices

- system is too small
- team is too small
- overhead outweighs benefits
- boundaries are unclear

## 19.5 Strong balanced answer

"I like microservices when the domain boundaries are clear and independent deployment provides real value. But they add complexity, so I don’t think they should be used just for fashion."

That sounds mature.

---

# 20. Workflow automation and process design

This section is especially valuable for you.

## 20.1 What workflow automation really means

Workflow automation is not just triggering emails or scripts.  
It means encoding business logic into controlled steps.

## 20.2 Common workflow elements

- input/request
- validation
- routing
- assignment
- approval
- rejection/rework
- escalation
- completion
- notifications
- audit logging

## 20.3 Good workflow design principles

- clear entry point
- clear ownership at each step
- observable state transitions
- meaningful exception handling
- no hidden magic
- no ambiguous approvals
- traceable history

## 20.4 Why you should emphasize this

Your experience already includes:

- approval workflow
- escalation workflow
- autonomous action pipeline
- workflow automation based on business conditions

This is one of your strongest bridges into MDG.

---

# 21. Logging, monitoring, and debugging

Enterprise interviewers like engineers who think operationally.

## 21.1 Why logging matters

Logs help:

- trace requests
- diagnose failures
- audit actions
- investigate data issues
- support production operations

## 21.2 Good logging principles

- log meaningful context
- avoid sensitive data exposure
- include identifiers/correlation clues
- separate info/warn/error meaningfully

## 21.3 Why monitoring matters

Monitoring helps identify:

- service failures
- high latency
- workflow bottlenecks
- replication failures
- unusual error spikes

## 21.4 Strong debugging framework

When asked how you debug:

1. reproduce the problem
2. isolate the affected layer
3. inspect logs/data
4. test assumptions
5. find root cause
6. implement fix
7. verify no regression

This structured answer works well in almost any round.

---

# 22. Testing in enterprise systems

## 22.1 Types of testing to know

- unit testing
- integration testing
- end-to-end testing
- regression testing
- user acceptance testing

## 22.2 Why testing matters especially in governance systems

Because mistakes in governed data systems can have large downstream impact.

Examples:

- approval logic bug
- validation bug
- duplicate check bug
- integration mapping bug

## 22.3 Good testing examples for MDG-like systems

- create record with valid data
- reject missing mandatory fields
- verify duplicate detection
- verify correct approver routing
- verify rejection and rework path
- verify activation only after approval
- verify replication to downstream system

---

# 23. System design thinking for this role

You may get light system design questions.

## 23.1 If asked: design a governed master data system

You can break it into:

- UI/data-entry layer
- API/backend layer
- validation/rule engine
- workflow engine
- staging store
- active store
- audit log
- integration/replication layer
- notifications
- monitoring

## 23.2 Good design questions to ask yourself

- where does validation happen?
- how do approvals work?
- how is duplicate detection handled?
- what if downstream sync fails?
- who can activate data?
- what is logged?
- how are changes audited?

---

# 24. Behavioral and managerial depth

This role explicitly mentions:

- team decisions
- contributing across teams
- knowledge sharing
- analytical skills
- collaboration

So do not neglect this section.

## 24.1 What interviewers want behaviorally

They want to know if you:

- communicate clearly
- work well with others
- take ownership
- stay calm under ambiguity
- learn fast
- make structured decisions

## 24.2 STAR method

Always answer stories with:

- Situation
- Task
- Action
- Result

## 24.3 Best themes to prepare

- solving manual inefficiency
- learning a new domain quickly
- resolving a production issue
- handling unclear requirements
- improving a workflow
- taking ownership without being asked
- balancing speed vs correctness

---

# 25. Deep preparation for "Tell me about yourself"

A strong answer has 4 parts:

1. who you are professionally now
2. what your strongest work has been
3. what this role needs that matches you
4. why you want this transition

### Deep structure

- present role/background
- notable production work
- engineering strengths
- enterprise/governance interest
- role alignment

---

# 26. Deep preparation for "Why should we hire you?"

Best structure:

- what you already bring
- why it matters for this role
- how you handle your gap
- why your ramp-up will be fast

### Sample answer logic

- real backend production systems
- workflow/process mindset
- strong data/API/infrastructure base
- serious preparation in MDG
- strong learning ability

---

# 27. How to answer SAP-specific questions without overclaiming

You must sound confident without faking expertise.

## Good formula

- define concept clearly
- explain business purpose
- mention process flow
- connect to enterprise impact
- if necessary, clarify implementation depth honestly

### Example

"My understanding of staging in MDG is that it acts as the governed working area where proposed changes are processed before activation. I haven’t implemented that directly in SAP yet, but conceptually it’s similar to having a controlled intermediate state before data becomes operational."

That answer is both honest and intelligent.

---

# 28. Resume deep mapping section

This section helps you convert every major resume item into interview value.

## 28.1 Acharya Ecosystem -> what it proves

- production ownership
- API design at scale
- platform thinking
- workflow automation
- user impact
- infrastructure responsibility

## 28.2 Nidhi DBaaS -> what it proves

- approval flow design
- backend automation
- secure provisioning
- auth-aware architecture
- governed resource allocation
- operations efficiency

## 28.3 AI analytics microservice -> what it proves

- event/data-driven analysis
- automation logic
- actionable outputs
- service isolation
- business-user-oriented output

## 28.4 AI voice service -> what it proves

- independent service ownership
- experimentation
- deployment of locally hosted models
- quality-oriented engineering

## 28.5 Education and certifications -> what they prove

- AI/ML base
- ongoing learning
- comfort with containers/cloud/security topics
- self-driven upskilling

---

# 29. Hard questions and how to survive them

## Q: You don’t have SAP MDG experience. Why should we consider you?

**Answer logic:**

- acknowledge gap honestly
- point to transferable backend/workflow/data strengths
- show serious preparation
- show fast learning mindset

## Q: Are you more backend than full stack?

**Answer logic:**

- yes, backend is deepest strength
- but you understand end-to-end feature flow
- comfortable with UI requirements and full lifecycle ownership
- interested in broader engineering scope

## Q: If we put you on SAP MDG work, how will you ramp up?

**Answer logic:**

- start with core concepts and business processes
- understand domain and workflows
- study current implementation and customizations
- shadow real cases
- map known engineering principles to the platform

---

# 30. Final 7-day deep revision model

Use this file like a textbook.

## Day 1

Read sections:

- 1 to 7  
  Focus on master data and MDG concepts

## Day 2

Read sections:

- 8 to 12  
  Focus on data quality, BRF+, duplicate logic, replication, SAP technical awareness

## Day 3

Read sections:

- 13 to 18  
  Focus on full stack, backend, API, DB, auth

## Day 4

Read sections:

- 19 to 23  
  Focus on microservices, workflow automation, logging, testing, system design

## Day 5

Read sections:

- 24 to 29  
  Focus on behavioral, resume mapping, hard questions

## Day 6

Mock answers:

- 20 SAP MDG questions
- 20 backend/API/DB questions
- 10 behavioral questions

## Day 7

Revision only:

- definitions
- key flows
- your intro
- your STAR stories
- bridge statements between your resume and SAP MDG

---

# 31. Master cheat sheet

## SAP MDG

- governed master data platform
- controlled change requests
- staging area before activation
- active area after approval
- validations + derivations
- BRF+ rules
- duplicate checks
- workflow approvals
- replication to other systems

## Your fit

- strong backend engineer
- real production systems
- workflow automation experience
- API and database depth
- infrastructure ownership
- strong learning potential

## Best keywords to use

- governance
- data quality
- workflow
- auditability
- controlled change
- validation
- enterprise consistency
- process improvement

---

# 32. Final mental model

If you remember nothing else, remember this:

## SAP MDG = enterprise controlled master data lifecycle

It is not just data entry.
It is not just CRUD.
It is:

- request
- validation
- review
- approval
- activation
- distribution
- auditability

## Your bridge

Your background already gives you strong foundations in:

- controlled workflows
- backend business logic
- validation
- APIs
- databases
- production systems

So your mission in the interview is to make the interviewer feel:
"He doesn’t have years of SAP MDG implementation yet, but he clearly understands the concepts, speaks like an engineer, and can ramp up fast."

That is the performance target.

---

# 33. Final confidence statement

Perfection cannot be guaranteed in any interview.  
But deep preparation can absolutely make you perform at your best.

If you study this file together with [`accenture_full_stack_interview_guide.md`](accenture_full_stack_interview_guide.md), you will walk in with:

- domain vocabulary
- conceptual depth
- answer structure
- project mapping
- confidence in your own strengths
- better control over your weak areas

That is how you maximize your interview performance.
