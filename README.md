# AREST libraries

Shared vocabularies for [AREST](https://github.com/sam-lippert/arest) applications, written as FORML 2 readings. An
application names the ones it needs as dependencies, and its readings go on from theirs.

| Library | What it says |
| --- | --- |
| [messages](messages) | Messaging, even between two people: a Message, its body, its Chat and its position there |
| [agents](agents) | Agents, their definitions and models, the chats they use, and what a message commits a store to |
| [organizations](organizations) | Organizations, the Apps they have, and what an organization may do |
| [identity](identity) | A User's profile and the sessions they log in to |
| [business](business) | Offerings, customers, receivables, subscriptions, usage, a ledger and cost attribution |
| [connectors](connectors) | What connectors to common services share, and the interface a mail connector fills |

A library is a schema: object types, fact types, constraints, derivation rules and defaults. It holds no facts of an
application. Where a library has an `example` folder, that is an application of its own, so nothing that uses the library
takes its facts over.

## Using one

Clone this repository beside your application and name the library in the application's `package.json`:

```json
{
  "name": "my-app",
  "kind": "app",
  "dependencies": {
    "arest-messages": "file:../arest-libraries/messages"
  }
}
```

A library finds the ones it depends on in this same repository.
