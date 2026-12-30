# AREST libraries

Shared vocabularies for [AREST](https://github.com/sam-lippert/arest) applications, written as FORML 2 readings. An
application names the ones it needs as dependencies, and its readings go on from theirs.

| Library | What it says |
| --- | --- |
| [base](base) | A person, an organization, a country, a state and a vehicle, each declared once with what identifies it |
| [messages](messages) | Messaging, even between two people: a Message, its body, its Chat and its position there |
| [agents](agents) | Agents, their definitions and models, the chats they use, and what a message commits a store to |
| [agent-services](agent-services) | The services an agent's model runs on (Claude, OpenAI): a call filled from the Agent, its Chat and the Messages, whose answer is the chat's next message |
| [organizations](organizations) | Organizations, the Apps they have, and what an organization may do |
| [identity](identity) | A User's profile and the sessions they log in to |
| [business](business) | Offerings, customers, receivables, subscriptions, usage, a ledger and cost attribution; customer requests, issues, tasks, decisions and roles |
| [decisions](decisions) | How a decision is reached: the choice and the ways it can go, scenarios tried before it, what experts say against them, what is recommended, and what came of it |
| [connectors](connectors) | How common services are called (Claude, ClickHouse, GitHub, Gmail, OpenAI, PostHog, Resend, Slack, Stripe), and the interface a mail connector fills |
| [sql-dialects](sql-dialects) | The vendor SQL type for each SQL value type, per dialect (SQLite, PostgreSQL, MySQL, SQL Server, Oracle, Db2, ClickHouse) |
| [vercel-ai](vercel-ai) | The Vercel AI SDK's core and React surfaces, bound as predicates by module path and symbol name |

A library is a schema: object types, fact types, constraints, derivation rules and defaults. The connector libraries
also say what a service or a vendor says of itself: the address a service is called at and the headers it takes, a
dialect's types, an SDK's symbols. No library holds a fact of an application, and none holds a secret. Where a library
has an `example` folder, that is an application of its own, so nothing that uses the library takes its facts over.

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
