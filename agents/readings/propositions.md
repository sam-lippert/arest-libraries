# Propositions

## Description

<!-- A PROPOSITION IS A STATEMENT THAT A FACT HOLDS, which the store may or may not hold. It is not a
     Fact: Fact is a subtype of Event (metamodel instances.md), so minting one asserts that something
     happened, and a claim that is false is exactly what 'contradicted' has to hold.

     A Proposition is spelled as reflect:facts spells a stored row, '<FactType>:1=v|2=v', so a claim
     and the row that would make it true have one spelling. What a message claims is a Proposition, and so is what an admin's Chat Message asserts
     (conversation.md). It stays outside the metamodel until the judgment seams record every judgment as
     Propositions. -->
<!-- WHICH FACT TYPE a Proposition is of: read off its spelling, '<FactType>:...', and stated as a fact so
     a rule can range over it -- the authorization fact types, for one, whose Propositions only an
     admin's message may assert. -->

## Domain Metadata

Domain 'propositions' has Description 'A statement that a fact holds, which the store may or may not hold: held when the store holds that fact, contradicted when the store holds another value where a uniqueness constraint allows only one.'.

## Entity Types

Proposition(.Statement) is an entity type.

## Value Types

The data type of Statement is text.

## Fact Types

### Intended rules, in canonical form:
###   + Proposition is held if some Fact that the store holds is that Proposition.
###   + Proposition is contradicted if that Proposition is of some Fact Type that some uniqueness
###     constraint spans and some Fact that the store holds is of that Fact Type and plays the same
###     value at the roles that constraint spans and a different value at some role it does not.
### reflect:facts is read on demand, so no derivation can join to it yet, and FORML2 has no form for
### "the store holds". No rule here derives either, so neither is marked derived: whoever reads a
### Proposition asserts it as their judgment, recorded with the Completion that produced it. An application
### that calculates one says the rule, and the rule's mark makes the fact type semi-derived there.
### Held and contradicted exclude each other on any store whose uniqueness constraints hold.
Proposition is held.

Proposition is contradicted.

Proposition is of Fact Type.
  Each Proposition is of at most one Fact Type.

## Instance Facts

### NOT COMPUTED YET: these two Implementations, Backus formulas over the store, are bound to no function of the
### program.
### propositions:key cuts a spelling to its fact type and the values at the roles a uniqueness
### constraint over that fact type spans.
Fact Type 'PropositionIsHeld' is activated by Predicate 'propositions:held'.
Predicate 'propositions:held' has Implementation '/or ∘ α eq ∘ distl ∘ [id, reflect:facts]'.

Fact Type 'PropositionIsContradicted' is activated by Predicate 'propositions:contradicted'.
Predicate 'propositions:contradicted' has Implementation '/or ∘ α (and ∘ [eq ∘ α propositions:key, not ∘ eq]) ∘ distl ∘ [id, reflect:facts]'.
