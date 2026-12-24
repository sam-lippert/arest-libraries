# Agent Chat

## Entity Types

Tool Call(.Tool Call Id) is an entity type.

# An Agent Chat is a kind of Chat (the messages library), identified as every Chat is, by its Chat Id. Which messages
# belong to it, and at which Position, is the messages library's to say. What stays here is whom it is for, what
# agent uses it, and how it is served.
Agent Chat is a subtype of Chat.

# A Chat Message is a Message that belongs to an Agent Chat. Its body and when it was sent are the Message's own facts
# (Message has Message Body, Message has Timestamp). What is said of it here is the role its speaker had, and what it
# called.
Chat Message is a subtype of Message.
* Each Chat Message is a Message that belongs to some Agent Chat.

## Value Types

Message Role is a value type.
  The possible values of Message Role are 'user', 'assistant', 'system', 'developer', 'tool'.

Tool Call Id is a value type.

# What the model wrote for the call to be given, in JSON as the model API returns it. A model may write what is no JSON,
# or name a parameter the predicate has not, so it is kept as written and checked where the call is made.
Tool Arguments is a value type.
  The data type of Tool Arguments is largeText.

Streaming Mode is a value type.
  The possible values of Streaming Mode are 'streaming', 'non-streaming'.

## Fact Types

### Agent Chat
Agent Chat is for User.
  Each Agent Chat is for exactly one User.
# The user of a chat is known or unknown: an unknown visitor is still a User. What makes a user known is the
# application's to say.
User is known.
# A conversation is modeled whole without an Agent. An Agent is an Agent
# Definition powering a model over an API, and it uses a chat; a chat held by
# an agent that is already running (a coding session) needs none.
Agent uses Agent Chat.
  For each Agent Chat, at most one Agent uses that Agent Chat.
Agent Chat uses Streaming Mode.
  Each Agent Chat uses exactly one Streaming Mode.
Agent Chat occurred at Timestamp.
  Each Agent Chat occurred at exactly one Timestamp.

### Chat Message
Chat Message has Message Role.
  Each Chat Message has exactly one Message Role.

### Tool Call
Chat Message invokes Predicate.
  It is possible that some Chat Message invokes more than one Predicate.

Tool Call is for Chat Message.
  Each Tool Call is for exactly one Chat Message.
Tool Call invokes Predicate.
  Each Tool Call invokes exactly one Predicate.
Tool Call has Tool Arguments.
  Each Tool Call has at most one Tool Arguments.
Tool Call has Result.
  Each Tool Call has at most one Result.

# The id is the model API's own (Anthropic tool_use.id, OpenAI tool_calls[].id,
# unique per call), so Tool Call(.Tool Call Id) above is the reference scheme.

### User actions
User closes Agent Chat.
  Each User, Agent Chat combination occurs at most once in the population of User closes Agent Chat.

## Constraints

If some Tool Call is for some Chat Message then that Chat Message has Message Role 'assistant'.

It is obligatory that if some Agent Chat is for some User then some Message belongs to that Agent Chat.

## Instance Facts

State Machine Definition 'Agent Chat' is for Object Type 'Agent Chat'.
Status 'Open' is initial in State Machine Definition 'Agent Chat'.
Status 'Closed' is defined in State Machine Definition 'Agent Chat'.
Status 'Closed' is terminal in State Machine Definition 'Agent Chat'.

# A MESSAGE MOVES NOTHING. Appending a Chat Message leaves the chat Open, so it
# is a fact recorded while the chat is Open, not a Transition from Open to Open: a definition states no
# loop, and an event that changes no status is no transition. Its write is the fact type's own, which
# the chat's links offer as they offer every fact type it plays a role in.

Transition 'close' is defined in State Machine Definition 'Agent Chat'.
Transition 'close' is from Status 'Open'.
Transition 'close' is to Status 'Closed'.
Transition 'close' is triggered by Event Type 'User closes Agent Chat'.

Domain 'agent-chat' has Description 'Multi-turn conversations between a User and an Agent. Models messages, tool calls, and streaming mode. Builds on agents.md.'.
