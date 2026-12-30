# Experts

### Asking those who know before deciding. An Expert is a field of knowledge, such as demand, cost, quality or competition,
### held by a role in the business or by an application. An Expert's work is to try to contradict the value a step was
### given, and to say what was found. One that finds nothing against a value has not shown it to be right: nothing here
### concludes that, and a recommendation says only that a path is promising and that nobody asked has spoken against it.

## Cross-domain References

### Scenario, Scenario Step, Valuation (from scenarios), Choice (from choices)
### Business Role (from roles), in the business library. App (from organizations)

## Value Types

Expert Name is a value type.
  The data type of Expert Name is text.
Expert Finding is a value type.
  The data type of Expert Finding is text.

## Entity Types

Expert(.Expert Name) is an entity type.

## Fact Types

Expert has Description.
  Each Expert has at most one Description.
Expert is held by Business Role.
  Each Expert, Business Role combination occurs at most once in the population of Expert is held by Business Role.
### An application whose readings hold the field. It can try a step on a copy of its own store and see what breaks.
Expert is held by App.
  Each Expert is held by at most one App.

### What was asked and found

Expert examines Scenario Step. +
  Each Expert, Scenario Step combination occurs at most once in the population of Expert examines Scenario Step.
Expert says Expert Finding of Scenario Step.
  Each Expert, Expert Finding, Scenario Step combination occurs at most once in the population of Expert says Expert Finding of Scenario Step.
Expert contradicts Valuation of Scenario Step.
  Each Expert, Valuation, Scenario Step combination occurs at most once in the population of Expert contradicts Valuation of Scenario Step.

### What follows

### An expert speaks against the value the step has now.
Scenario Step is contested. *
### Examined, and nothing was said against it. It says no more than that.
Scenario Step is uncontested by Expert. *
  Each Scenario Step, Expert combination occurs at most once in the population of Scenario Step is uncontested by Expert.
### Uncertain, and nobody who knows has been asked.
Scenario Step waits for an expert. *
Scenario has a bad step. *
Scenario has a contested step. *
Scenario is recommended for Choice. *
  Each Scenario, Choice combination occurs at most once in the population of Scenario is recommended for Choice.
Transition is recommended for Choice. *
  Each Transition, Choice combination occurs at most once in the population of Transition is recommended for Choice.

## Derivation Rules

+ Expert examines Scenario Step if that Expert says some Expert Finding of that Scenario Step.
+ Expert examines Scenario Step if that Expert contradicts some Valuation of that Scenario Step.
* Scenario Step is contested iff that Scenario Step has some Valuation and some Expert contradicts that Valuation of that Scenario Step.
* Scenario Step is uncontested by Expert iff that Expert examines that Scenario Step and it is not true that that Scenario Step is contested.
* Scenario Step waits for an expert iff that Scenario Step has Valuation 'uncertain' and it is not true that some Expert examines that Scenario Step.
* Scenario has a bad step iff that Scenario has some Scenario Step and that Scenario Step has Valuation 'bad'.
* Scenario has a contested step iff that Scenario has some Scenario Step and that Scenario Step is contested.
### What is recommended while the choice is open: a path from it with no step that is bad and none that an expert contests.
### More than one may be, and which of them is chosen is for whoever decides.
* Scenario is recommended for Choice iff that Scenario begins with that Choice and that Choice is open and it is not true that that Scenario has a bad step and it is not true that that Scenario has a contested step.
* Transition is recommended for Choice iff some Scenario is recommended for that Choice and that Scenario has some Scenario Step and that Scenario Step has Step Position 1 and that Scenario Step takes that Transition.

## Deontic Constraints

### Where nobody is sure, somebody who knows the field is asked.
It is forbidden that some Scenario Step waits for an expert.

## Domain Metadata

Domain 'experts' has Description 'Asking those who know before deciding: the fields of knowledge, who holds each, what each found about a step, what it contradicts, and what is recommended.'.
