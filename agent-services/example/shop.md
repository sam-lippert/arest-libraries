# A shop with two agents: an example application

### WHAT AN APPLICATION SAYS SO THAT ITS AGENTS ANSWER. The shop is made up. This is a package of its own that depends on the
### library, so an application composing arest-agent-services does not take over these facts.
### Say then that an Agent uses an Agent Chat, and state a user's message in that chat with its text and its time: the model
### is asked, and its answer is the chat's next message.

Domain 'shop' has Description 'A made-up shop with two agents, each on a service of its own.'.

## Instance Facts

### The models, and which service serves each.
AI Model 'claude-opus-5-6' has Name 'Claude Opus 5.6'.
AI Model 'claude-opus-5-6' is served by Federation 'claude'.
AI Model 'gpt-6.3-astra' has Name 'GPT-6.3 Astra'.
AI Model 'gpt-6.3-astra' is served by Federation 'openai'.

### The agents: what each is told, how much effort it takes and the rules that it writes under.
Agent Definition 'tea-desk' belongs to Domain 'shop'.
Agent Definition 'tea-desk' has Name 'Tea Desk'.
Agent Definition 'tea-desk' uses AI Model 'claude-opus-5-6'.
Agent Definition 'tea-desk' has Prompt 'You answer the customers of a tea shop.'.
Agent Definition 'tea-desk' has Effort Level 'low'.
Agent Definition 'tea-desk' writes under Constraint 'answers-are-brief'.
Agent 'tess' is instance of Agent Definition 'tea-desk'.
Agent Definition 'nut-desk' belongs to Domain 'shop'.
Agent Definition 'nut-desk' has Name 'Nut Desk'.
Agent Definition 'nut-desk' uses AI Model 'gpt-6.3-astra'.
Agent Definition 'nut-desk' has Prompt 'You answer the customers of a nut shop.'.
Agent 'nick' is instance of Agent Definition 'nut-desk'.

Constraint 'answers-are-brief' has Text 'It is obligatory that each answer is brief'.
Constraint 'answers-are-brief' has modality of Modality Type 'Deontic'.
Constraint 'answers-are-brief' is of Constraint Type 'DF_owa'.
Constraint 'answers-are-brief' spans Role 'MessageAnswersMessage.1'.

### The connections. No byte leaves while one is dry. Each key is a Domain Connection fact in the application's `.env`.
Domain 'shop' connects to Federation 'claude'.
DomainConnectsToFederation 'shop.claude' has Send Mode 'dry'.
Domain 'shop' connects to Federation 'openai'.
DomainConnectsToFederation 'shop.openai' has Send Mode 'dry'.
