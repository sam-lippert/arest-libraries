# AREST Agents: AI Behavioral Entities

## Entity Types

# The model an agent runs on is an AI Model and not a Model: an application may have models of its own, and two
# concepts may not share a name.
AI Model(.code) is an entity type.
Agent Definition(.id) is an entity type.
Tool(.Name) is an entity type.
Agent(.id) is an entity type.
# An Agent is a User: permissions are granted to Users, Access Roles and Organizations (metamodel security.md), so an
# agent session is granted what it may do the same way a person is.
Agent is a subtype of User.
Completion(.id) is an entity type.

## Value Types

Prompt is a value type.
  The data type of Prompt is largeText.

# What a definition runs at is part of what it is, so each is a fact about the Agent Definition and not a constant
# buried in one call's body: the call reads them.
#
# Effort Level is the API's `output_config.effort` (the model object's `effort`
# on a hosted agent). The levels are the API's own words.
Effort Level is a value type.
  The possible values of Effort Level are 'low', 'medium', 'high', 'xhigh', 'max'.
# The id the provider gave the definition when it was registered there: a
# hosted agent's `agent_...`. Its environment's id is the host's to keep.
Provisioned Id is a value type.
  The data type of Provisioned Id is text.
# The most one run of the definition may spend, in whole US cents at list price.
Session Budget is a value type.
  The data type of Session Budget is integer.

## Readings

### AI Model
AI Model has Name.
  Each AI Model has exactly one Name.

### Agent Definition
Agent Definition belongs to Domain.
  Each Agent Definition belongs to exactly one Domain.

Agent Definition has Name.
  Each Agent Definition has exactly one Name.

Agent Definition uses AI Model.
  Each Agent Definition uses exactly one AI Model.

Agent Definition has Prompt.
  Each Agent Definition has exactly one Prompt.

# A definition with no Effort Level runs at its AI Model's default
# which is why the model carries one too: the call never leaves the level to an unstated default.
Agent Definition has Effort Level.
  Each Agent Definition has at most one Effort Level.

AI Model has default- Effort Level.
  Each AI Model has at most one default Effort Level.

# The tools a definition may call. A tool is named as the API names it: a
# built-in toolset member ('bash', 'read', 'edit', ...) or a tool its host
# answers ('search_orders'). Granting is per definition, so one model can
# run read-only for triage and with an editor for remediation.
Agent Definition is granted Tool.
  Each Agent Definition, Tool combination occurs at most once in the population of Agent Definition is granted Tool.

Tool has Description.
  Each Tool has at most one Description.

# HOW IT WRITES IS ITS OWN. A rule of style, such as how it greets or which dialect it speaks, is a Constraint of
# the definition that writes under it. Whatever an agent of that definition writes is held to it, and what another
# writes is not. A rule of the business holds whoever writes, and is no fact of an agent.
Agent Definition writes under Constraint.
  Each Agent Definition, Constraint combination occurs at most once in the population of Agent Definition writes under Constraint.

# Caching is not a fact of the definition: a hosted agent's provider caches the
# repeated prefix of every run itself (tools, then prompt, then history), so
# what the model can say is the condition for a hit, a judged rule below: the
# prompt holds nothing that changes between runs. Whatever is about one run
# (an alert, a timestamp, an id) goes in that run's first message.
Constraint 'agent-prompt-is-stable-across-runs' has Text 'It is forbidden that an agent definition has a prompt that carries a value that changes from one run of it to the next'.
Constraint 'agent-prompt-is-stable-across-runs' has modality of Modality Type 'Deontic'.
Constraint 'agent-prompt-is-stable-across-runs' is of Constraint Type 'DF_owa'.
Constraint 'agent-prompt-is-stable-across-runs' spans Role 'AgentDefinitionHasPrompt.2'.

# Where a definition is registered as an agent object, and the id it got there.
Agent Definition is provisioned on Federation.
  Each Agent Definition is provisioned on at most one Federation.

Agent Definition has Provisioned Id.
  Each Agent Definition has at most one Provisioned Id.

Agent Definition has Session Budget.
  Each Agent Definition has at most one Session Budget.

### Agent
Agent is instance of Agent Definition.
  Each Agent is instance of at most one Agent Definition.
# An agent that runs as a session has no definition to point at, the way a Completion need not belong to an Agent. An
# Agent built from a definition has at most one.

Agent is for Object Type Instance.
  Each Agent is for at most one Object Type Instance.

### Completion
# A Completion is the model's interface: the text that went in, the text that
# came out, and when. An Agent is not part of it, so a completion a running session answered has none.
Completion belongs to Agent.
  Each Completion belongs to at most one Agent.

Completion has input- Text.
  Each Completion has exactly one input Text.

Completion has output- Text.
  Each Completion has at most one output Text.

Completion occurred at Timestamp.
  Each Completion occurred at exactly one Timestamp.

### Predicate connection
Predicate invokes Agent Definition.
  Each Predicate invokes at most one Agent Definition.
