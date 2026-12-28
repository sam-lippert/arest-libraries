# Stripe

### STRIPE'S DOCUMENTS, each identified by its id, and how Stripe is called. There is no Stripe Subscription here: a
### subscription is the business's own Subscription, and which system bills it is that business's fact.

## Entity Types

Stripe Customer(.id) is an entity type.
Stripe Invoice(.id) is an entity type.
Stripe Charge(.id) is an entity type.
Stripe Payment Method(.id) is an entity type.
Stripe Price(.id) is an entity type.
Stripe Product(.id) is an entity type.
Stripe Payment Intent(.id) is an entity type.

## Instance Facts

### HOW STRIPE IS CALLED: its Federation, with its address and its headers.
### A credential is not said here: the Domain Connection fact that carries a Secret Reference is each application's own,
### in its `.env`.
### The API version is not pinned here. With no version said a key reads in its account's default, so an application
### that reads paths of one version says it: Federation 'stripe' has Header 'Stripe-Version' with Header Value '...'.
Federation 'stripe' has URL 'https://api.stripe.com/v1'.
Federation 'stripe' has Header 'Authorization' with Header Value 'Bearer'.
Federation 'stripe' authenticates with Header 'Authorization'.
### A document of Stripe's is read alone, by its id in the path of its collection (REST Dialect 'path'), and nothing is
### written to it from here.
Federation 'stripe' speaks REST Dialect 'path'.
Federation 'stripe' has Kind 'rest'.

### Each Stripe document is identified at its id. Which of its fields a fact type is read at is an application's to say,
### of the fact types it declares (`Fact Type is federated at JSON Path`).
Object Type 'Stripe Customer' is backed by Federation 'stripe'.
Object Type 'Stripe Customer' has URI '/customers'.
Object Type 'Stripe Customer' is identified at JSON Path 'id'.
Object Type 'Stripe Invoice' is backed by Federation 'stripe'.
Object Type 'Stripe Invoice' has URI '/invoices'.
Object Type 'Stripe Invoice' is identified at JSON Path 'id'.
Object Type 'Stripe Charge' is backed by Federation 'stripe'.
Object Type 'Stripe Charge' has URI '/charges'.
Object Type 'Stripe Charge' is identified at JSON Path 'id'.
Object Type 'Stripe Payment Method' is backed by Federation 'stripe'.
Object Type 'Stripe Payment Method' has URI '/payment_methods'.
Object Type 'Stripe Payment Method' is identified at JSON Path 'id'.
Object Type 'Stripe Price' is backed by Federation 'stripe'.
Object Type 'Stripe Price' has URI '/prices'.
Object Type 'Stripe Price' is identified at JSON Path 'id'.
Object Type 'Stripe Product' is backed by Federation 'stripe'.
Object Type 'Stripe Product' has URI '/products'.
Object Type 'Stripe Product' is identified at JSON Path 'id'.
Object Type 'Stripe Payment Intent' is backed by Federation 'stripe'.
Object Type 'Stripe Payment Intent' has URI '/payment_intents'.
Object Type 'Stripe Payment Intent' is identified at JSON Path 'id'.

Domain 'stripe-documents' has Description 'How Stripe is called, and the object types its documents are, each identified by its id and read at its collection. No secret is said here.'.
