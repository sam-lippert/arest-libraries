# Work

### What there is to put right or bring about, and the work that does it. An Issue is something wrong or wanting, and
### someone raises it. A Task is a piece of work, for a role until a person has it. Tasks address an issue, and the issue
### is resolved when each of them is done. A task waits while another that blocks it is not done, and it is set aside
### while a hold on it is not lifted.
### What shows that a task is done is each trade's own to say, by a fact it asserts or a rule it states: a change
### released, a vehicle returned to service, a letter sent. Where a trade keeps its work, such as a code repository or a
### garage, is that trade's own too, and is no work itself.

## Cross-domain References

### Business Role (from roles)

## Value Types

### How soon something is to be done. Which levels there are is the business's own to say.
Priority is a value type.
  The data type of Priority is text.

## Entity Types

Issue(.id) is an entity type.
Task(.id) is an entity type.
Hold(.id) is an entity type.

## Fact Types

### The issue
Issue has Title.
  Each Issue has at most one Title.
Issue is raised by User.
  Each Issue is raised by at most one User.
Issue has Priority.
  Each Issue has at most one Priority.

### The task
Task has Title.
  Each Task has at most one Title.
Task addresses Issue.
  Each Task, Issue combination occurs at most once in the population of Task addresses Issue.
### Whose work it is, whoever does it.
Task is for Business Role.
  Each Task is for at most one Business Role.
Task is assigned to User.
  Each Task is assigned to at most one User.
Task is blocked by Task.
  Each Task, Task combination occurs at most once in the population of Task is blocked by Task.
  Task is blocked by Task is acyclic.
Task is begun.
### Asserted, or derived where an application's rule says when it is.
Task is done.

### The hold. Each pause is a hold of its own, placed and lifted.
Hold sets aside Task.
  Each Hold sets aside exactly one Task.
Hold is lifted.

### What follows
Task is set aside. *
### A task that blocks it is not done.
Task is held up. *
Issue has unfinished- Task. *
Issue is resolved. *

## Derivation Rules

* Task is set aside iff some Hold sets aside that Task and it is not true that that Hold is lifted.
* Task1 is held up iff that Task1 is blocked by some Task2 and it is not true that that Task2 is done.
* Issue has unfinished- Task iff that Task addresses that Issue and it is not true that that Task is done.
* Issue is resolved iff some Task1 addresses that Issue and it is not true that that Issue has some unfinished- Task2.

## Deontic Constraints

### A person given a task holds the role it is for.
It is obligatory that if some Task is for some Business Role and that Task is assigned to some User then that User holds that Business Role.

## Instance Facts

### A task is listed until it is begun, in hand while it is worked on, and done from either. It goes forward only: one put
### off is set aside by a hold, beside its machine.
State Machine Definition 'Task' is for Object Type 'Task'.
Status 'Listed' is defined in State Machine Definition 'Task'.
Status 'In Hand' is defined in State Machine Definition 'Task'.
Status 'Done' is defined in State Machine Definition 'Task'.
Status 'Listed' is initial in State Machine Definition 'Task'.
Status 'Done' is terminal in State Machine Definition 'Task'.
Transition 'begin-task' is defined in State Machine Definition 'Task'.
  Transition 'begin-task' is from Status 'Listed'.
  Transition 'begin-task' is to Status 'In Hand'.
  Transition 'begin-task' is triggered by Event Type 'Task is begun'.
Transition 'close-task' is defined in State Machine Definition 'Task'.
  Transition 'close-task' is from Status 'In Hand'.
  Transition 'close-task' is to Status 'Done'.
  Transition 'close-task' is triggered by Event Type 'Task is done'.
Transition 'close-listed-task' is defined in State Machine Definition 'Task'.
  Transition 'close-listed-task' is from Status 'Listed'.
  Transition 'close-listed-task' is to Status 'Done'.
  Transition 'close-listed-task' is triggered by Event Type 'Task is done'.

## Domain Metadata

Domain 'work' has Description 'What there is to put right or bring about: issues, the tasks that address them, whose work each is, what a task waits on, and whether an issue is resolved.'.
