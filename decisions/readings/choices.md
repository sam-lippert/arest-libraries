# Choices

### What stands to be decided, before it is. A Choice comes up at a step of a process, and the ways it can go are the
### ways that lead on from that step, so nobody lists them a second time. It is weighed by criteria, and it is open until
### a Decision (the business library's) settles it: who decided, when and why are the Decision's to say, and so is which
### decision replaces it. What is tried out before the decision is a Scenario (scenarios.md).

## Cross-domain References

### Decision, Reason (from decisions), Issue (from work), in the business library
### User, Status, Transition (from the metamodel)

## Value Types

Choice Name is a value type.
  The data type of Choice Name is text.
Criterion Name is a value type.
  The data type of Criterion Name is text.

## Entity Types

Choice(.Choice Name) is an entity type.
Criterion(.Criterion Name) is an entity type.

## Fact Types

### The choice

### What is asked, in words.
Choice has Text.
  Each Choice has at most one Text.
### The step it comes up at. Choices about different things may come up at the same step of the process each goes through.
Choice comes up at Status.
  Each Choice comes up at exactly one Status.
Transition is an alternative of Choice. *
  Each Transition, Choice combination occurs at most once in the population of Transition is an alternative of Choice.
Choice is weighed by Criterion.
  Each Choice, Criterion combination occurs at most once in the population of Choice is weighed by Criterion.
### Who is to make it.
Choice is put to User.
  Each Choice is put to at most one User.
### An issue that can be put right in more than one way calls for a choice.
Issue calls for Choice.
  Each Issue, Choice combination occurs at most once in the population of Issue calls for Choice.

### The decision

Decision settles Choice. +
  Each Decision, Choice combination occurs at most once in the population of Decision settles Choice.
Decision settles Issue. +

### What follows

### By a decision in force: one that is replaced settles nothing any more.
Choice is settled. *
Choice is open. *
Choice waits on User. *

## Derivation Rules

* Transition is an alternative of Choice iff that Choice comes up at some Status and that Transition is from that Status.
+ Decision settles Issue if that Decision settles some Choice and that Issue calls for that Choice.
* Choice is settled iff some Decision settles that Choice and that Decision is in force.
* Choice is open iff that Choice comes up at some Status and it is not true that that Choice is settled.
* Choice waits on User iff that Choice is put to that User and that Choice is open.

## Domain Metadata

Domain 'choices' has Description 'What stands to be decided: the step of a process it comes up at, the ways it can go, the criteria it is weighed by, whom it is put to, and whether it is still open.'.
