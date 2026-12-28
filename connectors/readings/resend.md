# Resend

### WHAT ONLY RESEND HAS OF A MAIL. Resend fills the mail connector interface (mail.md) as any mail connector does. Its own id
### for a mail it sent is this connector's, not the interface's: a mail read from a mail store has none.

## Value Types

Resend Id is a value type.

## Fact Types

Sent Mail has Resend Id.
  Each Sent Mail has at most one Resend Id.
  For each Resend Id, at most one Sent Mail has that Resend Id.

## Instance Facts

### HOW RESEND IS CALLED: its Federation, with its address and the headers it takes.
### A credential is not said here: the Domain Connection fact that carries a Secret Reference is each application's own,
### in its `.env`.
### api.resend.com sits behind Cloudflare with the browser-integrity check on. It refuses a request whose User-Agent it
### does not recognise and answers 403 with the Cloudflare body 'error code: 1010', which reads like a revoked credential
### rather than a blocked client: with one key, a language runtime's default agent got 403 on every endpoint, read-only
### ones included, while curl, a named client and a browser agent all got 200. So the Federation names a client; any
### agent that is not a runtime's default works.
Federation 'resend' has URL 'https://api.resend.com'.
Federation 'resend' has Header 'Authorization' with Header Value 'Bearer'.
Federation 'resend' has Header 'User-Agent' with Header Value 'arest-connectors/1.0'.
Federation 'resend' authenticates with Header 'Authorization'.
Federation 'resend' has Kind 'rest'.

### WHAT WAS SENT, LISTED: GET /emails answers the latest sends first, each with its id, recipients, sender, subject, the
### time it was created, its last event (delivered, bounced, opened and the rest) and the Message-ID mail knows it by,
### Resend's own, the one a recipient's answer names. One page of the latest hundred is read and no more: an application
### asks after what it sent in the hours before, and the whole history, paged at Resend's rate limit on every read, is no
### application's to hold. Each row is a Sent Mail (mail.md), keyed by Resend's id; a row with no Message-ID yet (one
### still queued) has none said of it. The first recipient is read, as its bare address (|addr): a yield takes one value
### of a row, and the list names the others in the same array.
###     sync ['resend-sent', {}]
Source 'resend-sent' has URL 'https://api.resend.com'.
Source 'resend-sent' uses Connector 'listResendSent'.
Connector 'listResendSent' fetches with Fetcher 'fetch'.
Connector 'listResendSent' translates with Translator 'fed:page'.
Function 'listResendSent' is backed by Federation 'resend'.
Function 'listResendSent' has callback URI '/emails'.
Function 'listResendSent' is called with HTTP Method 'GET'.
Function 'listResendSent' has Query Parameter 'limit' with Parameter Value '100'.
Function 'listResendSent' reads rows at JSON Path '$.data'.
Function 'listResendSent' yields Fact Type 'Sent Mail has Resend Id' with Role 'SentMailHasResendId.1' from JSON Path '$.id'.
Function 'listResendSent' yields Fact Type 'Sent Mail has Resend Id' with Role 'SentMailHasResendId.2' from JSON Path '$.id'.
Function 'listResendSent' yields Fact Type 'Sent Mail is sent to Email Address' with Role 'SentMailIsSentToEmailAddress.1' from JSON Path '$.id'.
Function 'listResendSent' yields Fact Type 'Sent Mail is sent to Email Address' with Role 'SentMailIsSentToEmailAddress.2' from JSON Path '$.to[0]|addr'.
Function 'listResendSent' yields Fact Type 'Sent Mail has Subject' with Role 'SentMailHasSubject.1' from JSON Path '$.id'.
Function 'listResendSent' yields Fact Type 'Sent Mail has Subject' with Role 'SentMailHasSubject.2' from JSON Path '$.subject'.
Function 'listResendSent' yields Fact Type 'Sent Mail was created at Timestamp' with Role 'SentMailWasCreatedAtTimestamp.1' from JSON Path '$.id'.
Function 'listResendSent' yields Fact Type 'Sent Mail was created at Timestamp' with Role 'SentMailWasCreatedAtTimestamp.2' from JSON Path '$.created_at|iso'.
Function 'listResendSent' yields Fact Type 'Sent Mail has Internet Message Id' with Role 'SentMailHasInternetMessageId.1' from JSON Path '$.id'.
Function 'listResendSent' yields Fact Type 'Sent Mail has Internet Message Id' with Role 'SentMailHasInternetMessageId.2' from JSON Path '$.message_id|msgid'.
Function 'listResendSent' yields Fact Type 'Sent Mail has Delivery Event' with Role 'SentMailHasDeliveryEvent.1' from JSON Path '$.id'.
Function 'listResendSent' yields Fact Type 'Sent Mail has Delivery Event' with Role 'SentMailHasDeliveryEvent.2' from JSON Path '$.last_event'.

Domain 'resend' has Description 'How Resend is called, the Source that lists what it sent, and what only Resend has of a mail: its own id for it. No secret is said here.'.
