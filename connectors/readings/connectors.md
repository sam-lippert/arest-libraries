# Connectors

### WHAT CONNECTORS TO COMMON SERVICES SHARE: the object types a service's documents are, and what only that service has. The
### metamodel declares what a Federation, a Source, a Connector and a Fetcher are (federation.md); mail.md is the interface any
### mail connector fills. The library holds no instances: which services an application calls, at which address and with which
### headers, and which object type each backs, are that application's facts. example/ shows an application's.

## Entity Types

### Stripe's documents, each identified by its id. There is no Stripe Subscription here: a subscription is the business's
### own Subscription, and which system bills it is that business's fact.
Stripe Customer(.id) is an entity type.
Stripe Invoice(.id) is an entity type.
Stripe Charge(.id) is an entity type.
Stripe Payment Method(.id) is an entity type.
Stripe Price(.id) is an entity type.
Stripe Product(.id) is an entity type.
Stripe Payment Intent(.id) is an entity type.

## Value Types

Email Address is a value type.

### RESEND'S OWN ID for a mail it sent is this connector's, not the mail interface's: a mail read from a mail store has none.
Resend Id is a value type.

## Fact Types

Sent Mail has Resend Id.
  Each Sent Mail has at most one Resend Id.
  For each Resend Id, at most one Sent Mail has that Resend Id.

Domain 'connectors' has Description 'What connectors to common services share: the object types a service''s documents are, and what only that service has.'.
