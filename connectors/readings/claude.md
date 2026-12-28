# Claude

### HOW CLAUDE IS CALLED: the Federation of Anthropic's Messages API, with its address and the headers every request takes.
### The key rides x-api-key bare, and every request names the API version.
### A credential is not said here: the Domain Connection fact that carries a Secret Reference is each application's own,
### in its `.env`.
### A key that is not scoped to a workspace must name the workspace on every request (without it the API answers 400).
### That header, 'anthropic-workspace-id', and the workspace's id are the application's to say.

## Instance Facts

Federation 'claude' has URL 'https://api.anthropic.com'.
Federation 'claude' has Header 'x-api-key'.
Federation 'claude' authenticates with Header 'x-api-key'.
Federation 'claude' has Header 'anthropic-version' with Header Value '2023-06-01'.
Federation 'claude' has Header 'Content-Type' with Header Value 'application/json'.
Federation 'claude' has Kind 'rest'.

Domain 'claude-connector' has Description 'How Claude, Anthropic''s Messages API, is called. No secret is said here.'.
