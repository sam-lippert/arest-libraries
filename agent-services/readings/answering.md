# Answering: What a Model Is Asked

### THREE ENTITIES' OWN FACTS MAKE THE REQUEST. The Agent gives its definition's model, instructions, effort and the rules
### it writes under. The Chat gives which messages, each answer after what it answers. Each Message gives its role and its
### text. Nothing is worded for one service here: the AI Model says which service serves it, so a chat goes to another
### service by naming another model, and how each service is asked is a file of its own beside this one.

## Domain Metadata

Domain 'answering' has Description 'What the model of an Agent is asked in a Chat, and which message its answer is to: the model, the instructions and the rules of the Agent, and the messages of the Chat in their order.'.

## Value Types

### Why a model stopped, in its service's own word. An answer that the model refused to write has one, and no text.
Stop Reason is a value type.

## Fact Types

AI Model is served by Federation.
  Each AI Model is served by at most one Federation.

### The answer is a Message of the same Chat, and an assistant's.
Message answers Message.
  Each Message answers at most one Message.
  Message answers Message is irreflexive.
Message is answered. *
* Message1 is answered iff some Message2 answers Message1.
Message belongs to Chat. +
+ Message1 belongs to Chat if Message1 answers Message2 and Message2 belongs to that Chat.
Chat Message has Message Role. +
+ Chat Message has Message Role 'assistant' if some Message1 is that Chat Message and Message1 answers some Message2.
Chat Message is answered until Stop Reason.
  Each Chat Message, Stop Reason combination occurs at most once in the population of Chat Message is answered until Stop Reason.

### WHERE A MESSAGE STANDS IN WHAT IS TOLD. A user's message stands at its own time, and an answer right after the message it
### answers, whenever its service gave it: a service need not say when it answered. A user's message that has no
### Timestamp is not told and gets no answer.
Message stands at Text. *
* Message stands at Text if that Message has some Timestamp and it is not true that that Message answers some Message2 and that Text is that Timestamp followed by Value ' 0'.
* Message1 stands at Text if Message1 answers Message2 and Message2 has some Timestamp and that Text is that Timestamp followed by Value ' 1'.

### Which message waits: the last that a user wrote in a chat that an Agent uses, until it is answered.
Message is followed. *
* Message1 is followed iff Message1 belongs to some Agent Chat and Message2 belongs to that Agent Chat and some Chat Message is Message2 and that Chat Message has Message Role 'user' and Message1 has some Timestamp1 and Message2 has some Timestamp2 and Timestamp1 < Timestamp2.
Chat Message is put to Agent Definition. *
* Chat Message is put to Agent Definition iff that Chat Message belongs to some Agent Chat and some Agent uses that Agent Chat and that Agent is instance of that Agent Definition.
Chat Message awaits an answer. *
* Chat Message awaits an answer iff that Chat Message has Message Role 'user' and that Chat Message is put to some Agent Definition and some Message is that Chat Message and that Message has some Message Body and it is not true that that Message is answered and it is not true that that Message is followed.
### A service that gave no answer is asked again at a Timestamp of its own, for as long as the message waits.
Chat Message is to be answered at Timestamp.
  Each Chat Message, Timestamp combination occurs at most once in the population of Chat Message is to be answered at Timestamp.

### What the model is told
Chat Message is put to AI Model. *
* Chat Message is put to AI Model iff that Chat Message is put to some Agent Definition and that Agent Definition uses that AI Model.
Chat Message is put to Federation. *
* Chat Message is put to Federation iff that Chat Message is put to some AI Model and that AI Model is served by that Federation.
Chat Message is put under Prompt. *
* Chat Message is put under Prompt iff that Chat Message is put to some Agent Definition and that Agent Definition has that Prompt.
Chat Message is put under Text. *
* Chat Message is put under Text iff that Chat Message is put to some Agent Definition and that Agent Definition writes under some Constraint and that Constraint has that Text.
Chat Message is put at Effort Level. *
* Chat Message is put at Effort Level if that Chat Message is put to some Agent Definition and that Agent Definition has that Effort Level.
* Chat Message is put at Effort Level if that Chat Message is put to some Agent Definition and that Agent Definition uses some AI Model and that AI Model has default that Effort Level and it is not true that that Agent Definition has some Effort Level2.
### The chat so far, with the message itself. A message that has no text is not told, as an answer that was refused has none.
Chat Message is put with Message. *
* Chat Message is put with Message2 if some Message1 is that Chat Message and Message1 belongs to some Agent Chat and Message2 belongs to that Agent Chat and Message1 stands at some Text1 and Message2 stands at some Text2 and Text2 is at most Text1 and Message2 has some Message Body and some Chat Message2 is Message2 and Chat Message2 has Message Role 'user'.
* Chat Message is put with Message2 if some Message1 is that Chat Message and Message1 belongs to some Agent Chat and Message2 belongs to that Agent Chat and Message1 stands at some Text1 and Message2 stands at some Text2 and Text2 is at most Text1 and Message2 has some Message Body and some Chat Message2 is Message2 and Chat Message2 has Message Role 'assistant'.

## Instance Facts

Fact Type 'Chat Message is put to AI Model' is for a call alone.
Fact Type 'Chat Message is put to Federation' is for a call alone.
Fact Type 'Chat Message is put under Prompt' is for a call alone.
Fact Type 'Chat Message is put under Text' is for a call alone.
Fact Type 'Chat Message is put at Effort Level' is for a call alone.
Fact Type 'Chat Message is put with Message' is for a call alone.
Fact Type 'Message stands at Text' is for a call alone.
