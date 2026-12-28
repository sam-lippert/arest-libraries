# Connections: an example application

### What an application says of a service it connects to. The service is made up. This is a package of its own that depends on
### the library, so an application composing arest-connectors does not take over these facts.

## Instance Facts

### How the service is called: its address, the headers it takes, and the one the secret is written into. The secret itself is
### a Domain Connection fact in the application's `.env`.
Federation 'example-mail' has URL 'https://api.mail.example.com'.
Federation 'example-mail' has Header 'Authorization' with Header Value 'Bearer'.
Federation 'example-mail' authenticates with Header 'Authorization'.
Federation 'example-mail' has Kind 'rest'.

### What an application adds to a connector of the library: here the address of its own ClickHouse service, which
### the library leaves to it. The address is made up.
Federation 'clickhouse' has URL 'https://clickhouse.example.com:8443'.

### What is read from it: the list of what was sent, a Sent Mail a row.
Source 'example-sent' has URL 'https://api.mail.example.com'.
Source 'example-sent' uses Connector 'listExampleSent'.
Connector 'listExampleSent' fetches with Fetcher 'fetch'.
Connector 'listExampleSent' translates with Translator 'fed:page'.
Function 'listExampleSent' is backed by Federation 'example-mail'.
Function 'listExampleSent' has callback URI '/sent'.
Function 'listExampleSent' is called with HTTP Method 'GET'.
Function 'listExampleSent' reads rows at JSON Path '$.data'.
Function 'listExampleSent' yields Fact Type 'Sent Mail has Subject' with Role 'SentMailHasSubject.1' from JSON Path '$.id'.
Function 'listExampleSent' yields Fact Type 'Sent Mail has Subject' with Role 'SentMailHasSubject.2' from JSON Path '$.subject'.
