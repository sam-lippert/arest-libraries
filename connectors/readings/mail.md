# Mail

### THE MAIL CONNECTOR INTERFACE. What any mail connector says of the mail it reads, whichever service or store holds
### it: a mail service's API (Resend's list of what it sent, resend.md) or a mail store on disk read through a
### Fetcher (an application's own mailbox folders). A connector fills these fact types from its own source and keeps what only
### it has, such as a service's own id for a mail, in its own readings beside its Function. An app says what a mail is
### to it: a Sent Mail is not a Message, since a Message is correspondence and is an app's.

## Entity Types

### WHAT WAS SENT. A Sent Mail is a mail as the source that holds it records it, by the id that source gives it (a
### service's own id, or the Message-ID where the source is a mail store): whom it went to, its subject, when it was
### created, the Message-ID mail knows it by (the one a recipient's answer names), its last event where the source
### reports one (delivered, bounced, opened and the rest), and the Source it was read from.
Sent Mail(.id) is an entity type.

## Value Types

Email Address is a value type.
Subject is a value type.
Internet Message Id is a value type.
Delivery Event is a value type.

## Fact Types

### A mail may go to several addresses (a reply to all): each is a fact, as many as a read brings.
Sent Mail is sent to Email Address.
  Each Sent Mail, Email Address combination occurs at most once in the population of Sent Mail is sent to Email Address.
Sent Mail has Subject.
  Each Sent Mail has at most one Subject.
Sent Mail was created at Timestamp.
  Each Sent Mail was created at at most one Timestamp.
Sent Mail has Internet Message Id.
  Each Sent Mail has at most one Internet Message Id.
### The last event changes as the mail goes (sent, delivered, opened), so each read replaces it. A mail store keeps no
### later event: a mail read from its sent folder has the event that reading it there is, 'sent'.
Sent Mail has Delivery Event. **
  Each Sent Mail has at most one Delivery Event.
### Where a mail was read from tells an app what it can know of it: a mail service's list, or a mailbox's own folder.
Sent Mail is read from Source.
  Each Sent Mail, Source combination occurs at most once in the population of Sent Mail is read from Source.

Domain 'mail' has Description 'The mail connector interface: the facts any mail connector says of the mail it reads, whether from a mail service API or a mail store on disk, which an app reads alike whichever connector filled them.'.
