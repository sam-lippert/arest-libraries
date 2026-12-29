# Messages

## Description

<!-- This library is messaging alone, even between two people: a Message, its body, when it was sent, the Chat it
     belongs to and its position there. An email, a chat message and a reply are each a kind of Message, and a chat with an
     agent is a kind of Chat, declared where its own vocabulary lives. What a message asserts, asks, requests or proposes,
     and its elementarization by CSDP, is an agent's reading of it and lives in the agents library: without agents, a
     person can work out what to do with a message on their own.

     An application that reads its messages from a mailbox marks their facts `++`: a federated fact is a derivation, cached
     and overridable. It writes its own messages, and a read adds the ones it reads, so a message a store holds wins for
     its key and a sync adds the ones it does not hold. Message Body is not `Body`, which a law library has for a
     governmental body.

     A message is what its sender wrote, sent once, so it has one Message Body and one Timestamp, and a
     message a store holds keeps its own where a sync reads another. It belongs to one Chat, the messages that are
     exchanged together, and has one Position, which no other message of that Chat has. Messaging orders by Position, and
     not by which message a message answers: that relation is a ring whose acyclicity is checked only through its
     transitive closure, and following it is a recursive derivation. Which message a mail answers is the
     mail's In-Reply-To, read where mail is read.

     An application may derive which Chat a Message belongs to, as a thread of mail does from what each mail answers, and
     marks that fact type `+`. A Message still belongs to one Chat, whether that was said or follows. -->

## Domain Metadata

Domain 'messages' has Description 'Messaging, even between two people: a Message, its body, when it was sent, the Chat it belongs to and its position there.'.

## Entity Types

Message(.Message Id) is an entity type.
Chat(.Chat Id) is an entity type.

## Value Types

Message Id is a value type.

Chat Id is a value type.

Message Body is a value type.
  The data type of Message Body is largeText.

## Fact Types

### Asserted here. An application that derives a message's text, time or chat from what it holds says the rule, and marks the
### fact type there: a derived fact type has its rule.
Message has Message Body.
  Each Message has at most one Message Body.
Message has Timestamp.
  Each Message has at most one Timestamp.

Message belongs to Chat.
  Each Message belongs to at most one Chat.
  It is possible that more than one Message belongs to the same Chat.
Message has Position.
  Each Message has at most one Position.

For each Chat and Position, at most one Message belongs to that Chat and has that Position.
For each Chat, message.position values are sequential from 0.
