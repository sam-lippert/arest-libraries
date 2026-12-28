# Vercel AI SDK Chat UI

<!-- Checked against the npm registry on 2026-11-17: ai 7.0.173, @ai-sdk/react 4.0.177, @ai-sdk/vue
     4.0.173, @ai-sdk/svelte 5.0.173 and ai-elements 1.9.1, each package's type declarations read for
     what it exports. useAssistant is no longer exported, useObject is no longer experimental (the
     experimental_ name is its deprecated alias), and a route answers useChat with a UI message stream:
     toDataStreamResponse and toAIStreamResponse are gone. AI Elements' components are not exports of
     a package: the ai-elements CLI copies each component's source from the AI Elements registry into
     the project through shadcn, where it is the project's own module, and its Response is now
     MessageResponse in the message module. -->

## Instance Facts

### Packages

JS Package '@ai-sdk/react' has Version '^4.0.0'.
JS Package '@ai-sdk/react' has Description 'Vercel AI SDK React UI bindings: useChat, useCompletion and useObject, each holding the UI state of one stream a route answers.'.
JS Package '@ai-sdk/react' has Package Manager 'npm'.

JS Package '@ai-sdk/vue' has Version '^4.0.0'.
JS Package '@ai-sdk/vue' has Description 'Vercel AI SDK Vue UI bindings, the chat, completion and object state of @ai-sdk/react for Vue 3.'.
JS Package '@ai-sdk/vue' has Package Manager 'npm'.

JS Package '@ai-sdk/svelte' has Version '^5.0.0'.
JS Package '@ai-sdk/svelte' has Description 'Vercel AI SDK Svelte UI bindings, the chat, completion and object state of @ai-sdk/react for Svelte 5.'.
JS Package '@ai-sdk/svelte' has Package Manager 'npm'.

JS Package 'ai-elements' has Version '^1.9.0'.
JS Package 'ai-elements' has Description 'The AI Elements CLI: adds a component to a project by copying its source from the AI Elements registry through shadcn (npx ai-elements add <component>), so the component is a module of the project and the package exports nothing. The CLI is deprecated at the end of November 2026 for shadcn/ui''s own.'.
JS Package 'ai-elements' has Package Manager 'npm'.

### React hooks

Predicate 'useChat' is exported from JS Package '@ai-sdk/react'.
Predicate 'useChat' has Module Path '@ai-sdk/react'.
Predicate 'useChat' has Symbol Name 'useChat'.
Predicate 'useChat' has Description 'React hook holding one chat: returns {id, messages, status, error, sendMessage, regenerate, stop, resumeStream, addToolOutput, setMessages, clearError}; the text being typed is the caller''s own state. Consumes the UI message stream a route answers (createUIMessageStreamResponse, or toUIMessageStreamResponse on a streamText result).'.

Predicate 'useCompletion' is exported from JS Package '@ai-sdk/react'.
Predicate 'useCompletion' has Module Path '@ai-sdk/react'.
Predicate 'useCompletion' has Symbol Name 'useCompletion'.
Predicate 'useCompletion' has Description 'React hook for single-turn text completion: returns the completion as it streams, its input with handleInputChange and handleSubmit, complete to ask directly, stop, isLoading and error.'.

Predicate 'useObject' is exported from JS Package '@ai-sdk/react'.
Predicate 'useObject' has Module Path '@ai-sdk/react'.
Predicate 'useObject' has Symbol Name 'useObject'.
Predicate 'useObject' has Description 'React hook for streaming a typed object matching a schema. Takes {api, schema, id, initialValue, ...}; returns {object, submit, isLoading, error, stop}. Pairs with server-side streamObject.'.

### AI Elements components, as the CLI adds them to a project

Predicate 'Conversation' has Module Path '@/components/ai-elements/conversation'.
Predicate 'Conversation' has Symbol Name 'Conversation'.
Predicate 'Conversation' has Description 'Scrollable container for chat messages, held at its foot as rows arrive; ConversationContent holds the messages and ConversationScrollButton returns to the foot.'.

Predicate 'Message' has Module Path '@/components/ai-elements/message'.
Predicate 'Message' has Symbol Name 'Message'.
Predicate 'Message' has Description 'One chat turn, styled by who it is from (user or assistant); MessageContent holds its parts.'.

Predicate 'PromptInput' has Module Path '@/components/ai-elements/prompt-input'.
Predicate 'PromptInput' has Symbol Name 'PromptInput'.
Predicate 'PromptInput' has Description 'Composable input form for chat: PromptInputTextarea, PromptInputSubmit and attachment and tool slots, submitting on Enter.'.

Predicate 'Response' has Module Path '@/components/ai-elements/message'.
Predicate 'Response' has Symbol Name 'MessageResponse'.
Predicate 'Response' has Description 'Markdown renderer for streaming assistant text. Handles partial streaming gracefully and applies syntax highlighting to code blocks.'.

Predicate 'Reasoning' has Module Path '@/components/ai-elements/reasoning'.
Predicate 'Reasoning' has Symbol Name 'Reasoning'.
Predicate 'Reasoning' has Description 'Collapsible disclosure for a model''s reasoning, beside its reply without dominating the visible chat; ReasoningTrigger and ReasoningContent are its parts.'.

### Server-side responses (paired with the hooks)

Predicate 'createUIMessageStreamResponse' is exported from JS Package 'ai'.
Predicate 'createUIMessageStreamResponse' has Module Path 'ai'.
Predicate 'createUIMessageStreamResponse' has Symbol Name 'createUIMessageStreamResponse'.
Predicate 'createUIMessageStreamResponse' has Description 'Builds the HTTP Response carrying a UI message stream, the protocol useChat reads from its route; a streamText result answers the same through its toUIMessageStreamResponse method.'.

Predicate 'pipeUIMessageStreamToResponse' is exported from JS Package 'ai'.
Predicate 'pipeUIMessageStreamToResponse' has Module Path 'ai'.
Predicate 'pipeUIMessageStreamToResponse' has Symbol Name 'pipeUIMessageStreamToResponse'.
Predicate 'pipeUIMessageStreamToResponse' has Description 'Writes a UI message stream to a Node ServerResponse, for a server that answers with a response object of its own.'.

Domain 'vercel-chat' has Access 'public'.
Domain 'vercel-chat' has Description 'Vercel AI SDK React UI surface (@ai-sdk/react), the UI message stream a route answers it with, and the AI Elements components a project adds through the registry.'.
