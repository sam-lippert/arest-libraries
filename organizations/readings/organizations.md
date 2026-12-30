# AREST Organizations: Access Control

<!-- Organization, and the Slug that identifies it, are the base library's. -->

## Entity Types

App(.Slug) is an entity type.
Domain(.Slug) is an entity type.
Federation(.Name) is an entity type.
Generator(.Name) is an entity type.

<!-- The services an application calls, and the Federations that back them, are the connectors library's. -->

## Value Types

Email is a value type.
Access is a value type.
  The possible values of Access are 'private', 'public'.
Label is a value type.
App Type is a value type.
  The possible values of App Type are 'standard', 'chat'.

## Fact Types

### Organization

<!-- `Organization has Name` is not declared here: an Organization is an Object Type Instance and so a Function
     (core.md), and the metamodel's `Function has Name` is the fact type an `Organization 'x' has Name 'y'`
     sentence says. -->

User owns Organization.
  For each Organization, at most one User owns that Organization.

User administers Organization.

User belongs to Organization.

<!-- An organization is a group a permission is granted to (metamodel security.md, Authorization): a member is
     authorized for what its organization is. -->
Organization is authorized for Permission on Function.
  Each Organization, Permission, Function combination occurs at most once in the population of Organization is authorized for Permission on Function.

+ User is authorized for Permission on Function if that User belongs to some Organization and that Organization is authorized for that Permission on that Function.

### User

User has Email.
  Each User has at most one Email.
  For each Email, exactly one User has that Email.

### App

App has Name.
  Each App has at most one Name.

App has App Type.
  Each App has at most one App Type.

App has URI.
  Each App has at most one URI.

App has navigable- Domain.
  Each App has some navigable Domain.

App belongs to Organization.
  Each App belongs to at most one Organization.

App uses Generator. +

<!-- The app's auth context. An app need have no users, and in one that has no auth context every operation is
     permitted. An app that asserts this fact names the fact type whose population answers whether a caller may
     follow a link; lambda (auth:designation) reads it, and an app that asserts none offers every link to every
     caller. The named fact type's first role is the user; a unary one (`User is authorized`) permits the login
     every operation on every resource, a wider one narrows by operation and by resource. -->
App answers authorization with Fact Type.
  Each App answers authorization with at most one Fact Type.

### Domain

Domain has Name.
  Each Domain has at most one Name.

Domain belongs to App.
  Each Domain belongs to at most one App.

Domain belongs to Organization.
  Each Domain belongs to at most one Organization.

Domain has Label.
  Each Domain has at most one Label.

Domain has Access.
  Each Domain has at most one Access.
<!-- Optional, not mandatory: every domain an application composes is a Domain, the metamodel's own included, and most
     say no Access. Absence reads as private: a Domain with no Access value is not public. Access is read beside `User
     accesses Domain` rather than folded into it: see the note beside the derivation rules. -->

## Value Types (continued)

### Derived Fact Types

User accesses Domain. +
App navigates Domain. +
App displays Object Type. +
App leads to Object Type. *
App lists Object Type. +
App lists Object Type in Position.

App extends App.

Domain depends on Domain.

## Constraints

### The Organizations a User owns go with the User: a deletion takes every fact its subject plays a role in.

Each App, App combination occurs at most once in the population of App extends App.
For each App and Object Type, that App lists that Object Type in at most one Position.
Each Domain, Domain combination occurs at most once in the population of Domain depends on Domain.

## Ring Constraints

No App extends itself.
No App may cycle back to itself via one or more traversals through App extends App.

No Domain depends on itself.
No Domain may cycle back to itself via one or more traversals through Domain depends on Domain.

## Derivation Rules

### A User who owns no Organization is given one named by its Email when it first authenticates: a creation, which is an Event
### Triggered Transition's output and no derivation.

+ User accesses Domain if User owns Organization and App belongs to that Organization and Domain belongs to that App.
+ User accesses Domain if User administers Organization and App belongs to that Organization and Domain belongs to that App.
+ User accesses Domain if User belongs to Organization and App belongs to that Organization and Domain belongs to that App.
<!-- There is no rule `User accesses Domain if Domain has Access 'public'`. Nothing in it binds the User, and binding one
     would store every User beside every public Domain, rows that carry between them the one bit `Domain has Access
     'public'` carries already. So public access is a fact about the Domain and stays one. Whoever asks whether a caller
     may reach a domain has both bound and reads both populations: membership here, openness in `Domain has Access`. -->

+ App navigates Domain if App has navigable Domain.
<!-- The object types an app displays are the entity types of the domains it navigates: an Object Type is a Function and
     belongs to a Domain the way every Function does (core.md); an app may assert more. Only an entity type is displayed:
     a value has no identity, so a value type is never a collection. -->
+ App displays Object Type if App navigates Domain and Object Type belongs to that Domain and that Object Type is of Object Kind 'entity'.
<!-- Of the object types an app displays, one that is a child of another of them (core.md) is led to from it, and the
     rest are what the app lists: the collections it starts with. An app may say of one that is led to that it lists
     it too, and in which Position: a list that people work from stands at the start, wherever else its entries are
     found. The lists that have a Position stand in its order, and the others after them by name. -->
* App leads to Object Type1 iff that App displays Object Type1 and Object Type1 is child of some Object Type2 and that App displays that Object Type2.
+ App lists Object Type if that App displays that Object Type and it is not true that that App leads to that Object Type.
+ App lists Object Type if that App lists that Object Type in some Position.
<!-- An app that displays an object type is rendered by the layer generator. -->
+ App uses Generator 'ilayer' if App displays some Object Type.
