# Identity: Users, Profiles, and Login Sessions

### The identity universe of discourse. User is the metamodel's (instances.md), and its reference scheme
### identifies it, so it is never restated here as a fact type. This reading adds the profile (display Name,
### unique Username) and the Login Session lifecycle (a state machine: anonymous, authenticated, locked, logged
### out, moved by the log-in and log-out events; a session is locked while a Lock on it is not released). Which users there are is
### the composing application's to say; example/ shows one.

## Entity Types

Login Session(.id) is an entity type.
Lock(.id) is an entity type.

## Value Types

Username is a value type.

## Fact Types

### Profile

User has Name.
  Each User has exactly one Name.
  It is possible that more than one User has the same Name.

User has Username.
  Each User has at most one Username.
  For each Username, at most one User has that Username.

### Login Session

Login Session belongs to User.
  Each Login Session belongs to exactly one User.
  It is possible that more than one Login Session belongs to the same User.

Login Session started at Timestamp.
  Each Login Session started at exactly one Timestamp.

### Login Session lifecycle events (Login Session SM triggers)

Login Session is logged in.
Login Session is logged out.

### A LOCK IS ITS OWN. A unary fact holds once, so a session said to be locked could not be locked a second time after it
### was unlocked. Each lock is a Lock, placed and released; a session is locked while a Lock on it is not released, and its
### machine only goes forward.
Lock holds Login Session.
  Each Lock holds exactly one Login Session.
Lock is released.
Login Session is locked. *

* Login Session is locked iff some Lock holds that Login Session and it is not true that that Lock is released.

## State Machine

State Machine Definition 'Login Session SM' is for Object Type 'Login Session'.
Status 'anonymous' is initial in State Machine Definition 'Login Session SM'.
Status 'authenticated' is defined in State Machine Definition 'Login Session SM'.
Status 'logged out' is defined in State Machine Definition 'Login Session SM'.
Status 'logged out' is terminal in State Machine Definition 'Login Session SM'.

Transition 'log-in' is defined in State Machine Definition 'Login Session SM'.
Transition 'log-in' is from Status 'anonymous'.
Transition 'log-in' is to Status 'authenticated'.
Transition 'log-in' is triggered by Event Type 'Login Session is logged in'.

Transition 'log-out' is defined in State Machine Definition 'Login Session SM'.
Transition 'log-out' is from Status 'authenticated'.
Transition 'log-out' is to Status 'logged out'.
Transition 'log-out' is triggered by Event Type 'Login Session is logged out'.
