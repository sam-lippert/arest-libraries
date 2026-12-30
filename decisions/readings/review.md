# Looking Back

### What came of a decision. Once it is known how a step went, that is said beside the value it was given, and where the
### two differ somebody says why. The next choice of the same kind is made with that in view. It is there to be looked at,
### and it recommends nothing.

## Cross-domain References

### Scenario, Scenario Step, Valuation (from scenarios), Choice (from choices), Reason (from decisions)

## Fact Types

Scenario Step turned out as Valuation.
  Each Scenario Step turned out as at most one Valuation.
Scenario Step went another way for Reason.
  Each Scenario Step, Reason combination occurs at most once in the population of Scenario Step went another way for Reason.
Scenario ended as Valuation.
  Each Scenario ended as at most one Valuation.

### What follows

### It was not as it had been valued.
Scenario Step went another way. *
### A choice that came up at the same step before, and is known to have ended.
Choice may learn from Scenario. *
  Each Choice, Scenario combination occurs at most once in the population of Choice may learn from Scenario.

## Derivation Rules

* Scenario Step went another way iff that Scenario Step turned out as some Valuation and it is not true that that Scenario Step has that Valuation.
* Choice1 may learn from Scenario iff Choice1 is open and Choice1 comes up at some Status and some Choice2 comes up at that Status and that Scenario begins with Choice2 and that Scenario ended as some Valuation.

## Deontic Constraints

It is obligatory that if some Scenario Step went another way then that Scenario Step went another way for some Reason.

## Domain Metadata

Domain 'review' has Description 'What came of a decision: how each step turned out beside the value it was given, why it went another way, how the scenario ended, and what a later choice may learn from it.'.
