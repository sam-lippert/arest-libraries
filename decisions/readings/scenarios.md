# Scenarios

### Trying a choice out before it is made. A Scenario is a path: a way chosen, then what others may do about it, then the
### next choice, and so on. Each Scenario Step takes one way on, and somebody says whether that is good, bad or uncertain.
### The values are words and not odds, since nobody knows the odds of most of what a business decides about.
### A path stays worth following while one step on it is not bad. When a path turns out bad, the others that start from
### the same choice are what is left to try.

## Cross-domain References

### Choice (from choices), Decision, Reason (from decisions), in the business library and here
### User, Status, Transition (from the metamodel)

## Value Types

Scenario Id is a value type.
  The data type of Scenario Id is text.
Scenario Step Id is a value type.
  The data type of Scenario Step Id is text.
Step Position is a value type.
  The data type of Step Position is integer.
Valuation is a value type.
  The possible values of Valuation are 'good', 'uncertain', 'bad'.
  The data type of Valuation is text.
Outside Event Name is a value type.
  The data type of Outside Event Name is text.
### Who acts from outside the business.
Outside Party is a value type.
  The possible values of Outside Party are 'customers', 'competitors', 'suppliers', 'workers', 'regulators'.
  The data type of Outside Party is text.
Reminder Number is a value type.
  The data type of Reminder Number is integer.

## Entity Types

Scenario(.Scenario Id) is an entity type.
Scenario Step(.Scenario Step Id) is an entity type.
Outside Event(.Outside Event Name) is an entity type.
Reminder(.Reminder Number) is an entity type.

## Fact Types

### What others may do

### An Outside Event is a step of a process where it is not ours to say how it goes on. The ways on are what may come of it.
Outside Event comes up at Status.
  Each Outside Event comes up at exactly one Status.
Outside Event has Text.
  Each Outside Event has at most one Text.
Outside Event is the doing of Outside Party.
  Each Outside Event is the doing of at most one Outside Party.
Transition is an outcome of Outside Event. *
  Each Transition, Outside Event combination occurs at most once in the population of Transition is an outcome of Outside Event.

### The path

Scenario has Scenario Step / Scenario Step is on Scenario.
  For each Scenario Step, exactly one Scenario has that Scenario Step.
Scenario Step has Step Position.
  Each Scenario Step has exactly one Step Position.
For each Scenario and Step Position, at most one Scenario Step is on that Scenario and has that Step Position.
### The way taken there: an alternative of a choice, or what came of an outside event.
Scenario Step takes Transition.
  Each Scenario Step takes exactly one Transition.
### Two choices can come up at the same step, so a step that chooses says for which.
Scenario Step decides Choice.
  Each Scenario Step decides at most one Choice.

### What each step is worth

### Anybody may propose a value, an agent too. It is a proposal until a User confirms it, and it says what it rests on.
Scenario Step has Valuation.
  Each Scenario Step has exactly one Valuation.
Scenario Step is valued for Reason.
  Each Scenario Step, Reason combination occurs at most once in the population of Scenario Step is valued for Reason.
User confirms Valuation of Scenario Step.
  Each User, Valuation, Scenario Step combination occurs at most once in the population of User confirms Valuation of Scenario Step.
Scenario Step is unconfirmed. *

### What to think of next

### A Reminder keeps something from being forgotten: once an outside event is on the path, another event or choice is to be
### thought of too, unless the event went one certain way. It says what to look at and never what is so.
Reminder follows Outside Event.
  Each Reminder, Outside Event combination occurs at most once in the population of Reminder follows Outside Event.
Reminder is ruled out by Transition.
  Each Reminder, Transition combination occurs at most once in the population of Reminder is ruled out by Transition.
Reminder brings up Outside Event.
  Each Reminder, Outside Event combination occurs at most once in the population of Reminder brings up Outside Event.
Reminder brings up Choice.
  Each Reminder, Choice combination occurs at most once in the population of Reminder brings up Choice.

### The decision

Decision chooses Scenario.
  Each Decision chooses at most one Scenario.

### What follows

### A step that is good or uncertain keeps its path alive.
Scenario Step keeps its path. *
Scenario is promising. *
### Every step on it is bad.
Scenario is bad. *
### The choice it was made to try.
Scenario begins with Choice. *
  Each Scenario, Choice combination occurs at most once in the population of Scenario begins with Choice.
### Another path from the same choice that is worth following, where this one is not.
Scenario may give way to Scenario. *
  Each Scenario, Scenario combination occurs at most once in the population of Scenario may give way to Scenario.
Scenario takes Transition. *
  Each Scenario, Transition combination occurs at most once in the population of Scenario takes Transition.
Scenario considers Outside Event. *
  Each Scenario, Outside Event combination occurs at most once in the population of Scenario considers Outside Event.
Scenario considers Choice. *
  Each Scenario, Choice combination occurs at most once in the population of Scenario considers Choice.
Reminder is out of place on Scenario. *
  Each Reminder, Scenario combination occurs at most once in the population of Reminder is out of place on Scenario.
Reminder applies to Scenario. *
  Each Reminder, Scenario combination occurs at most once in the population of Reminder applies to Scenario.
Scenario may go on with Outside Event. *
  Each Scenario, Outside Event combination occurs at most once in the population of Scenario may go on with Outside Event.
Scenario may go on with Choice. *
  Each Scenario, Choice combination occurs at most once in the population of Scenario may go on with Choice.
### Chosen by a decision in force.
Scenario is chosen. *
### Its choice is settled another way. It is kept, since a decision can be replaced.
Scenario is passed over. *

## Constraints

### Who decides how a step goes on is one or the other, us or somebody else.
For each Status, at most one of the following holds: some Choice comes up at that Status; some Outside Event comes up at that Status.

## Derivation Rules

* Transition is an outcome of Outside Event iff that Outside Event comes up at some Status and that Transition is from that Status.
* Scenario Step is unconfirmed iff that Scenario Step has some Valuation and it is not true that some User confirms that Valuation of that Scenario Step.
* Scenario Step keeps its path if that Scenario Step has Valuation 'good'.
* Scenario Step keeps its path if that Scenario Step has Valuation 'uncertain'.
* Scenario is promising iff that Scenario has some Scenario Step and that Scenario Step keeps its path.
* Scenario is bad iff that Scenario has some Scenario Step and it is not true that that Scenario is promising.
* Scenario begins with Choice iff that Scenario has some Scenario Step and that Scenario Step has Step Position 1 and that Scenario Step decides that Choice.
* Scenario1 may give way to Scenario2 iff Scenario1 is bad and Scenario1 begins with some Choice and Scenario2 begins with that Choice and Scenario2 is promising.
* Scenario takes Transition iff that Scenario has some Scenario Step and that Scenario Step takes that Transition.
* Scenario considers Outside Event iff that Scenario takes some Transition and that Transition is an outcome of that Outside Event.
* Scenario considers Choice iff that Scenario has some Scenario Step and that Scenario Step decides that Choice.
* Reminder is out of place on Scenario if that Reminder follows some Outside Event and that Scenario has some Scenario Step and it is not true that that Scenario considers that Outside Event.
* Reminder is out of place on Scenario if that Reminder is ruled out by some Transition and that Scenario takes that Transition.
* Reminder is out of place on Scenario if that Reminder brings up some Outside Event and that Scenario considers that Outside Event.
* Reminder is out of place on Scenario if that Reminder brings up some Choice and that Scenario considers that Choice.
* Reminder applies to Scenario iff that Reminder follows some Outside Event and that Scenario considers that Outside Event and it is not true that that Reminder is out of place on that Scenario.
* Scenario may go on with Outside Event iff some Reminder applies to that Scenario and that Reminder brings up that Outside Event.
* Scenario may go on with Choice iff some Reminder applies to that Scenario and that Reminder brings up that Choice.
+ Decision settles Choice if that Decision chooses some Scenario and that Scenario begins with that Choice.
* Scenario is chosen iff some Decision chooses that Scenario and that Decision is in force.
* Scenario is passed over iff that Scenario begins with some Choice and that Choice is settled and it is not true that that Scenario is chosen.

## Deontic Constraints

It is forbidden that some Decision chooses some Scenario and that Scenario is bad.
### A decision rests on values that somebody stands behind.
It is forbidden that some Decision chooses some Scenario and that Scenario has some Scenario Step and that Scenario Step is unconfirmed.

## Instance Facts

### A scenario is developed step by step until it is chosen, and it is looked back on when it is known how it ended
### (review.md). What may be added next is read from its reminders, and a path not chosen is passed over, which is no status
### of it.
State Machine Definition 'Scenario' is for Object Type 'Scenario'.
Status 'In Development' is defined in State Machine Definition 'Scenario'.
Status 'Chosen' is defined in State Machine Definition 'Scenario'.
Status 'Looked Back On' is defined in State Machine Definition 'Scenario'.
Status 'In Development' is initial in State Machine Definition 'Scenario'.
Status 'Looked Back On' is terminal in State Machine Definition 'Scenario'.
Transition 'choose-scenario' is defined in State Machine Definition 'Scenario'.
  Transition 'choose-scenario' is from Status 'In Development'.
  Transition 'choose-scenario' is to Status 'Chosen'.
  Transition 'choose-scenario' is triggered by Fact Type 'Decision chooses Scenario'.
Guard 'scenario-is-promising' guards Transition 'choose-scenario'.
Guard 'scenario-is-promising' references Fact Type 'Scenario is promising'.
Transition 'look-back-on-scenario' is defined in State Machine Definition 'Scenario'.
  Transition 'look-back-on-scenario' is from Status 'Chosen'.
  Transition 'look-back-on-scenario' is to Status 'Looked Back On'.
  Transition 'look-back-on-scenario' is triggered by Fact Type 'Scenario ended as Valuation'.

## Domain Metadata

Domain 'scenarios' has Description 'Paths tried out before a choice is made: what is chosen, what others may do about it, what each step is worth in words, what is still to be thought of, and which path a decision chooses.'.
