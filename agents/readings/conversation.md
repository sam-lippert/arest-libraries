# Conversation: Domain Evolution by CSDP over Messages

## Description

<!-- THE PROPERTIES ARE THE MESSAGE'S, AND THEY ARE AN AGENT'S. A Message is messaging's (the messages
     library: its body, when it was sent, what it responds to). What a message commits the store to, read
     by CSDP step 1, is said here of the Message, so a chat message, an email and a reply to it are
     elementarized the same way:

       Message 'm2' is elementarized.                        The event: CSDP step 1 has read it.
       Message 'm2' is elementarized by Agent 'a'.           Who read it.
       Message 'm2' asserts Proposition 'Plan ''Starter'' costs Monthly Price ''29''.'
                                                             A claim or an instruction: the sentence that
                                                             says it, in the words of a reading. A
                                                             Proposition is the metamodel's, and says of
                                                             itself whether the store holds it or
                                                             contradicts it.
       Message 'm2' asks about Fact Type 'F'.
       Message 'm2' requests Requested Action '...'.
       Message 'm2' proposes Schema Design 'sd'.             A rule or new vocabulary is a readings change:
                                                             the CSDP machine designs it, a User
                                                             approves it at step 6, and a deploy applies it.

     Where a message falls in its exchange is messaging's own fact (Message has Position). A grant needs no
     fact type of its own: it is a Proposition of an authorization fact type that an admin's message
     asserts. A Completion stays the record of a model call (agents.md), not of a reading. -->

## Domain Metadata

Domain 'conversation' has Description 'Domain evolution by CSDP over messages: who elementarized a Message, and what it asserts, asks, requests and proposes.'.

## Value Types

Requested Action is a value type.
  The data type of Requested Action is text.

## Fact Types

Message is elementarized.

Message is elementarized by Agent.
  Each Message is elementarized by at most one Agent.

Message asserts Proposition.
  Each Message, Proposition combination occurs at most once in the population of Message asserts Proposition.

Message asks about Fact Type.
  Each Message, Fact Type combination occurs at most once in the population of Message asks about Fact Type.

Message requests Requested Action.
  Each Message, Requested Action combination occurs at most once in the population of Message requests Requested Action.

Message proposes Schema Design.
  For each Schema Design, at most one Message proposes that Schema Design.

### A chat message from an admin: the user's turn in a chat that is for a User with Access Role 'admin'.
Chat Message is from an admin. *

## Derivation Rules

* Chat Message is from an admin iff that Chat Message has Message Role 'user' and that Chat Message belongs to some Agent Chat and that Agent Chat is for some User and that User has Access Role 'admin'.

<!-- NO MACHINE ON MESSAGE. Lambda names one State Machine per instance (main:sm_id: sm.<id>), so a
     machine declared for Message would seed the same machine as one declared for any kind of Message
     that has its own, and give it two current statuses. Whether a
     message has been read is the fact `Message is elementarized`; a kind of Message that needs a
     process declares its own machine. -->
