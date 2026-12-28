# Gmail

### HOW A GMAIL ACCOUNT'S MAIL IS REACHED: the Federation that stands for the account's inboxes, and the mbox connector,
### which reads what was sent from a copy of the account's mail store on disk. No authenticating header is declared: the
### inbox is read from that copy, and no Gmail API is called.
### A credential is not said here: the Domain Connection fact that carries a Secret Reference is each application's own,
### in its `.env`.

## Instance Facts

Federation 'gmail' has URL 'https://gmail.googleapis.com'.
Federation 'gmail' has Kind 'rest'.

### THE MBOX CONNECTOR. A mail store on disk, an offline copy of a mail account as a mail client keeps it, read through
### Fetcher 'mbox': each folder is an mbox file, the folder a Function's callback URI names, beside the INBOX file the
### connection's Secret Reference gives. It reads; it sends nothing and changes nothing in the store. What it says of a
### mail is what the mail connector interface declares (mail.md).

### WHAT WAS SENT FROM THE MAILBOX. A mail sent from the account is in the store's sent folder, beside the INBOX, and is
### read as a Sent Mail keyed by its Message-ID, as a mail store gives no other id: each address it went to (To or Cc, a
### row each), its subject, its time, its Message-ID and the Source it was read from, for one address at a time:
###     sync ['sent-mail-to', {email: 'customer@example.com'}]
### A MAIL IN THE SENT FOLDER WAS SENT, and reading it there is that event: the mail server took it, and the folder
### keeps no later event (delivered, bounced). So each mail read from it has Delivery Event 'sent', the event a mail
### service reports for a mail it has taken; a template with no placeholder outside its condition yields that text for
### every row with a Message-ID.
Source 'sent-mail-to' has URL 'https://gmail.googleapis.com'.
Source 'sent-mail-to' uses Connector 'readSentMailTo'.
Connector 'readSentMailTo' fetches with Fetcher 'mbox'.
Connector 'readSentMailTo' translates with Translator 'fed:page'.
### Fetcher 'mbox' reads the mbox file with the Python stdlib mailbox, read-only, one JSON row per message and
### recipient. An application that describes its Fetchers says so in its own vocabulary, and binds the host it runs on.

Function 'readSentMailTo' is backed by Federation 'gmail'.
Function 'readSentMailTo' has callback URI '/[Gmail].sbd/Sent Mail'.
Function 'readSentMailTo' is called with HTTP Method 'GET'.
Function 'readSentMailTo' has Query Parameter 'to' with Parameter Value '{email}'.
Function 'readSentMailTo' reads rows at JSON Path '$.messages'.
Function 'readSentMailTo' yields Fact Type 'Sent Mail is sent to Email Address' with Role 'SentMailIsSentToEmailAddress.1' from JSON Path '$.message_id'.
Function 'readSentMailTo' yields Fact Type 'Sent Mail is sent to Email Address' with Role 'SentMailIsSentToEmailAddress.2' from JSON Path '$.to'.
Function 'readSentMailTo' yields Fact Type 'Sent Mail has Subject' with Role 'SentMailHasSubject.1' from JSON Path '$.message_id'.
Function 'readSentMailTo' yields Fact Type 'Sent Mail has Subject' with Role 'SentMailHasSubject.2' from JSON Path '$.subject'.
Function 'readSentMailTo' yields Fact Type 'Sent Mail was created at Timestamp' with Role 'SentMailWasCreatedAtTimestamp.1' from JSON Path '$.message_id'.
Function 'readSentMailTo' yields Fact Type 'Sent Mail was created at Timestamp' with Role 'SentMailWasCreatedAtTimestamp.2' from JSON Path '$.date'.
Function 'readSentMailTo' yields Fact Type 'Sent Mail has Internet Message Id' with Role 'SentMailHasInternetMessageId.1' from JSON Path '$.message_id'.
Function 'readSentMailTo' yields Fact Type 'Sent Mail has Internet Message Id' with Role 'SentMailHasInternetMessageId.2' from JSON Path '$.message_id'.
Function 'readSentMailTo' yields Fact Type 'Sent Mail has Delivery Event' with Role 'SentMailHasDeliveryEvent.1' from JSON Path '$.message_id'.
Function 'readSentMailTo' yields Fact Type 'Sent Mail has Delivery Event' with Role 'SentMailHasDeliveryEvent.2' from JSON Path '{?message_id}sent{/message_id}'.
Function 'readSentMailTo' yields Fact Type 'Sent Mail is read from Source' with Role 'SentMailIsReadFromSource.1' from JSON Path '$.message_id'.
Function 'readSentMailTo' yields Fact Type 'Sent Mail is read from Source' with Role 'SentMailIsReadFromSource.2' from JSON Path '{@source}'.

Domain 'gmail-connector' has Description 'A Gmail account as a system of record, and the mbox connector that reads what was sent from a mail store on disk. No secret is said here.'.
