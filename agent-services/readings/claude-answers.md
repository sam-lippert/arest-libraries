# Answering with Claude

### Anthropic's Messages API. The instructions and the rules go at `system`, the chat at `messages`, and the text of the
### answer comes back in `content`. A field that no fact fills is left out, so a definition with no Effort Level runs at
### the service's own. A Message has one body, so an answer of more than one text is refused, and the
### call says so.

## Domain Metadata

Domain 'claude-answers' has Description 'How Claude answers a message of a chat: what Anthropic''s Messages API is sent and what its answer gives.'.

## Fact Types

Chat Message is put to Claude. *
* Chat Message is put to Claude iff that Chat Message awaits an answer and that Chat Message is put to Federation 'claude'.
Chat Message is put to Claude at Timestamp. *
* Chat Message is put to Claude at Timestamp iff that Chat Message is to be answered at that Timestamp and that Chat Message is put to Claude.

## Instance Facts

Function 'answerWithClaude' is backed by Federation 'claude'.
Function 'answerWithClaude' has callback URI '/v1/messages'.
Function 'answerWithClaude' is called with HTTP Method 'POST'.
Fact Type 'Chat Message is put to Claude' is activated by Predicate 'answerWithClaude'.
API 'ChatMessageIsPutToClaude.answerWithClaude' accepts Object Type 'Chat Message' as parameter.
Fact Type 'Chat Message is put to Claude at Timestamp' is activated by Predicate 'answerWithClaude'.
API 'ChatMessageIsPutToClaudeAtTimestamp.answerWithClaude' accepts Object Type 'Chat Message' as parameter.
Function 'answerWithClaude' sends Fact Type 'Chat Message is put to AI Model' with Role 'ChatMessageIsPutToAIModel.2' to JSON Path 'model'.
Function 'answerWithClaude' lists Fact Type 'Chat Message is put with Message' at JSON Path 'messages'.
Function 'answerWithClaude' orders JSON Path 'messages' by Fact Type 'Message stands at Text'.
Function 'answerWithClaude' sends Fact Type 'Chat Message has Message Role' with Role 'ChatMessageHasMessageRole.2' to JSON Path 'messages.*.role'.
Function 'answerWithClaude' sends Fact Type 'Message has Message Body' with Role 'MessageHasMessageBody.2' to JSON Path 'messages.*.content'.
Function 'answerWithClaude' sends Fact Type 'Chat Message is put under Prompt' with Role 'ChatMessageIsPutUnderPrompt.2' to JSON Path 'prompt'.
Function 'answerWithClaude' fills JSON Path 'system' with Body Template '{prompt}{?#Chat Message is put under Text}\n\nEach of these rules holds of what you write:\n{#Chat Message is put under Text}{/#Chat Message is put under Text}'.
Function 'answerWithClaude' sends Fact Type 'Chat Message is put at Effort Level' with Role 'ChatMessageIsPutAtEffortLevel.2' to JSON Path 'output_config.effort'.
Function 'answerWithClaude' fills JSON Path 'max_tokens' with Body Number '16000'.
Function 'answerWithClaude' yields Fact Type 'Message answers Message' with Role 'MessageAnswersMessage.1' from JSON Path 'id'.
Function 'answerWithClaude' yields Fact Type 'Message has Message Body' with Role 'MessageHasMessageBody.1' from JSON Path 'id'.
Function 'answerWithClaude' yields Fact Type 'Message has Message Body' with Role 'MessageHasMessageBody.2' from JSON Path 'content.*.text'.
Function 'answerWithClaude' yields Fact Type 'Chat Message is answered until Stop Reason' with Role 'ChatMessageIsAnsweredUntilStopReason.2' from JSON Path 'stop_reason'.
Event Type 'Message answers Message' can be created by Predicate 'answerWithClaude'.
Event Type 'Message has Message Body' can be created by Predicate 'answerWithClaude'.
Event Type 'Chat Message is answered until Stop Reason' can be created by Predicate 'answerWithClaude'.
