# Requests

### What customers ask of the business. A Customer Request is one thing asked, whatever it came by: a message, a form, a
### call. It may arrive before the business knows which customer sent it. One person takes it, so that two do not answer
### the same customer, and it is open until it is closed. The words exchanged about it are messages, and an application
### says how its messages belong to it. An issue may be raised for a request that needs work done, and the request waits on
### it until it is resolved. A request that needs a yes or a no is granted or refused by a decision.

## Cross-domain References

### Customer (from customers)
### Offering (from offerings)
### External System, External Reference (from customers)
### Issue, Priority (from work)
### Decision (from decisions)

## Value Types

Customer Request Id is a value type.
  The data type of Customer Request Id is text.

## Entity Types

Customer Request(.Customer Request Id) is an entity type.

## Fact Types

Customer Request is made by Customer.
  Each Customer Request is made by at most one Customer.
Customer Request arrives at Timestamp.
  Each Customer Request arrives at at most one Timestamp.
Customer Request is about Offering.
  Each Customer Request, Offering combination occurs at most once in the population of Customer Request is about Offering.
Customer Request has Priority.
  Each Customer Request has at most one Priority.
### Who has it.
Customer Request is taken by User.
  Each Customer Request is taken by at most one User.
Customer Request is closed at Timestamp.
  Each Customer Request is closed at at most one Timestamp.

### The issue. Several customers may meet the same one, and one request may raise several.
Issue is raised for Customer Request.
  Each Issue, Customer Request combination occurs at most once in the population of Issue is raised for Customer Request.
### Where an issue is kept in another system too, such as a tracker, under that system's own reference.
Issue is recorded in External System as External Reference.
  For each Issue and External System, that Issue is recorded in that External System as at most one External Reference.
  For each External System and External Reference, at most one Issue is recorded in that External System as that External Reference.

### The decision
Decision grants Customer Request.
  Each Decision, Customer Request combination occurs at most once in the population of Decision grants Customer Request.
Decision refuses Customer Request.
  Each Decision, Customer Request combination occurs at most once in the population of Decision refuses Customer Request.

### What follows
Customer Request is open. *
### Open, and nobody has it.
Customer Request is waiting to be taken. *
### Each issue raised for it that is not resolved.
Customer Request waits on Issue. *
### By a decision in force.
Customer Request is granted. *
Customer Request is refused. *

## Constraints

For each Decision and Customer Request, at most one of the following holds: that Decision grants that Customer Request; that Decision refuses that Customer Request.

## Derivation Rules

* Customer Request is open iff that Customer Request arrives at some Timestamp1 and it is not true that that Customer Request is closed at some Timestamp2.
* Customer Request is waiting to be taken iff that Customer Request is open and it is not true that that Customer Request is taken by some User.
* Customer Request waits on Issue iff that Issue is raised for that Customer Request and it is not true that that Issue is resolved.
* Customer Request is granted iff some Decision grants that Customer Request and that Decision is in force.
* Customer Request is refused iff some Decision refuses that Customer Request and that Decision is in force.

## Deontic Constraints

### A request is not granted by one decision in force and refused by another.
It is forbidden that some Customer Request is granted and that Customer Request is refused.

## Domain Metadata

Domain 'requests' has Description 'What customers ask of a business: who asked, about which offering, who has the request, whether it is still open, the issues it waits on, and whether it was granted or refused.'.
