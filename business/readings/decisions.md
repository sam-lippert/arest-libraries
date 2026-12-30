# Decisions

### What has been decided, who decided it, when and why. A decision may settle an issue. It is not rewritten: another replaces it, and the one replaced is no longer in force. How a
### decision is reached, by trying alternatives and asking experts, is said by the decisions library (arest-decisions).

## Cross-domain References

### Issue (from work)

## Value Types

Decision Id is a value type.
  The data type of Decision Id is text.
Reason is a value type.
  The data type of Reason is text.

## Entity Types

Decision(.Decision Id) is an entity type.

## Fact Types

### What was decided, in words.
Decision has Text.
  Each Decision has at most one Text.
Decision is made by User.
  Each Decision is made by at most one User.
Decision is made at Timestamp.
  Each Decision is made at at most one Timestamp.
Decision is made for Reason.
  Each Decision, Reason combination occurs at most once in the population of Decision is made for Reason.
Decision settles Issue.
  Each Decision, Issue combination occurs at most once in the population of Decision settles Issue.
Decision replaces Decision.
  Each Decision, Decision combination occurs at most once in the population of Decision replaces Decision.
  Decision replaces Decision is acyclic.

### What follows
### Made, and not replaced.
Decision is in force. *

## Derivation Rules

* Decision1 is in force iff that Decision1 is made by some User and it is not true that some Decision2 replaces that Decision1.

## Deontic Constraints

### Somebody answers for each decision.
It is obligatory that each Decision is made by some User.

## Domain Metadata

Domain 'decisions' has Description 'What has been decided: who decided it, when and why, which issues it settles, and which decision replaces another.'.
