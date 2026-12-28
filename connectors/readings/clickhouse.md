# ClickHouse

### HOW CLICKHOUSE IS CALLED: the header it takes and how its credential is encoded. Its address is not said here: a
### ClickHouse service has an address of its own, and where it is established follows from that, so both are the
### application's to say.
### A credential is not said here: the Domain Connection fact that carries a Secret Reference is each application's own,
### in its `.env`.

## Instance Facts

Federation 'clickhouse' has Header 'Authorization' with Header Value 'Basic'.
Federation 'clickhouse' authenticates with Header 'Authorization'.
### BASIC IS BASE64 OF user:password. The `.env` keeps the credential as "user:password"; the fetch and the performer
### send "Basic " and the base64 of the decrypted value. Without this line the host would send it raw, which ClickHouse
### refuses. An encoding the host does not write refuses the call, so a credential never leaves unencoded by accident.
Federation 'clickhouse' has Credential Encoding 'base64'.
Federation 'clickhouse' has Kind 'clickhouse'.

Domain 'clickhouse-connector' has Description 'How ClickHouse is called: its header and how its credential is encoded. No address and no secret is said here.'.
