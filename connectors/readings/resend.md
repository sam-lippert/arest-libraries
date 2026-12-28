# Resend

### WHAT ONLY RESEND HAS OF A MAIL. Resend fills the mail connector interface (mail.md) as any mail connector does. Its own id
### for a mail it sent is this connector's, not the interface's: a mail read from a mail store has none.

## Value Types

Resend Id is a value type.

## Fact Types

Sent Mail has Resend Id.
  Each Sent Mail has at most one Resend Id.
  For each Resend Id, at most one Sent Mail has that Resend Id.

Domain 'resend' has Description 'What only Resend has of a mail it sent: its own id for it.'.
