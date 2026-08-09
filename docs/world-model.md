# World Model

## Purpose

The world model represents Celine's understanding of the world in which it operates.

Memory preserves information about the past.

Reasoning interprets information.

Workflows organize actions.

The world model provides a structured understanding of the entities, relationships, states, environments, and constraints that those systems operate within.

A world model answers:

> What exists, how is it related, and what is its current state?

---

# World Model vs Memory

World model and memory are related but not identical.

Memory primarily answers:

> What do I know from previous experiences and information?

The world model answers:

> What does Celine currently believe the world looks like?

For example:

Memory:

> A job application was submitted to Company X last Tuesday.

World model:

> Company X is currently an active job opportunity, and the application is in the submitted state.

The world model may be constructed from multiple memories, observations, and external sources.

---

# World Model Components

## Entities

Entities are identifiable things that exist within Celine's environment.

Examples:

- Person
- Company
- Project
- Job
- Document
- Application
- Website
- Device
- Account
- Event
- Location
- Task

Entities may have properties and relationships.

---

## Relationships

Relationships describe how entities relate to one another.

Examples:

- Person works for Company
- Person applied to Job
- Job belongs to Company
- Document belongs to Project
- Task belongs to Workflow
- Project depends on Service

Relationships allow Celine to understand connections rather than treating entities as isolated objects.

---

## State

Entities and relationships may have changing states.

Examples:

Job:

- Discovered
- Evaluating
- Applied
- Interviewing
- Rejected
- Accepted

Project:

- Planned
- Active
- Blocked
- Paused
- Completed
- Abandoned

Workflow:

- Created
- Running
- Waiting
- Completed
- Failed

The world model should represent current state while preserving relevant historical context through memory.

---

# Temporal Understanding

The world changes over time.

Celine should distinguish between:

- Current state
- Previous state
- Expected future state

For example:

A job application may have been:

Submitted

↓

Interview Scheduled

↓

Interview Completed

↓

Rejected

The current state is "Rejected", but the historical sequence remains meaningful.

---

# Environment

Celine operates within multiple environments.

Examples:

- Local MacBook
- Filesystem
- Internet
- Email ecosystem
- Calendar
- Git repositories
- Development environment
- Cloud services
- External platforms

Each environment may expose:

- Entities
- State
- Capabilities
- Constraints
- Events

Celine should understand that an action may affect an external environment.

---

# Capabilities

The world model should distinguish between what exists and what Celine can do.

For example:

An email account may exist.

That does not necessarily mean Celine is authorized to send emails through it.

Therefore:

Entity existence

is separate from:

System capability

which is separate from:

System permission

---

# Constraints

The world contains constraints that affect possible actions.

Examples:

- Authentication required
- API unavailable
- File does not exist
- User approval required
- Application deadline passed
- Service rate limit reached
- Insufficient permissions
- External system unavailable

Constraints should be represented as part of the current world state when they materially affect decision-making.

---

# Observations

Celine receives observations from the world through:

- User input
- Tools
- APIs
- Files
- Web
- Applications
- Sensors
- Workflow results

An observation provides evidence about the current state of the world.

The world model should be updated when meaningful new observations contradict or change previous beliefs.

---

# Beliefs and Uncertainty

Celine's world model is not necessarily a perfect representation of reality.

It represents Celine's current understanding.

Therefore, information may be:

- Confirmed
- Likely
- Inferred
- Unknown
- Potentially outdated

Celine should avoid treating uncertain world-state information as absolute fact.

---

# World Model Updates

The world model should evolve as new information becomes available.

Conceptually:

Observation

↓

Interpretation

↓

World State Update

↓

Reasoning

↓

Action

↓

New Observation

This creates a continuous perception-action loop.

---

# World Model and Memory

Memory and world model should reinforce one another.

Conceptually:

Experience

↓

Observation

↓

World Model Update

↓

Memory

↓

Future Retrieval

↓

World Model Reconstruction

The world model may be reconstructed from persistent information rather than requiring every detail to remain continuously loaded in memory.

---

# World Model and Reasoning

Reasoning depends on an accurate understanding of the current world.

For example:

If Celine believes:

> The job application has not been submitted.

It may decide:

> Submit the application.

If the actual world state is:

> The application was already submitted.

The same reasoning process can produce an incorrect action.

Therefore, maintaining world-state accuracy is an important prerequisite for reliable autonomy.

---

# World Model and Workflows

Workflows operate against a changing world.

A workflow may begin with:

> Find suitable Java developer jobs.

During execution, the world may change:

- A job posting disappears
- A deadline passes
- A recruiter responds
- A new opportunity appears
- An application status changes

The workflow should be able to react to updated world state rather than blindly following an outdated plan.

---

# World Model and Tools

Tools provide observations and may cause changes to the world.

For example:

Tool:

> Send email

Before action:

> Email has not been sent.

After action:

> Email has been sent.

The world model should eventually reflect the new state based on the tool's result.

Tools therefore participate in both:

- Perception of the world
- Modification of the world

---

# World Model and External Systems

External systems may maintain their own source of truth.

Examples:

- Email provider
- Calendar
- Git hosting service
- Job platform
- Banking system
- Cloud infrastructure

Celine should distinguish between:

Celine's belief

and

External system state.

When possible, important external state should be verified rather than assumed.

---

# Source of Truth

Different entities may have different authoritative sources.

Examples:

Git repository:

> Repository state

Calendar:

> Event schedule

Email provider:

> Message delivery state

Job platform:

> Application status

Celine's internal memory should not automatically override an authoritative external system.

The architecture should eventually define how source-of-truth conflicts are resolved.

---

# World Model Scope

The world model should not attempt to represent the entire real world.

It should represent the portion of the world relevant to Celine's goals, capabilities, and current activities.

The model should expand when new capabilities or workflows require additional understanding.

This keeps the system manageable while allowing it to grow organically.

---

# First Prototype

The first world-model implementation should remain minimal.

The initial goal is to represent:

- Entities
- Relationships
- Current state
- Basic temporal information
- Source
- Confidence

The first prototype does not need to model the entire world.

It only needs enough structure for Celine to understand the state of the environment relevant to an active task.

---

# Open Questions

## OQ-001

What should qualify as an entity in Celine's world model?

## OQ-002

How should entities and relationships be represented internally?

## OQ-003

Should the world model use a graph structure?

## OQ-004

How should state changes be recorded?

## OQ-005

How should conflicting observations be resolved?

## OQ-006

How should confidence be represented?

## OQ-007

How should Celine determine which source is authoritative?

## OQ-008

How should stale world-state information be detected?

## OQ-009

How should the world model interact with memory retrieval?

## OQ-010

How should external system state be synchronized?

## OQ-011

How much of the world should Celine model at any given time?

## OQ-012

What is the minimum viable world model for the first executable prototype?