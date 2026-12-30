# Answering with OpenAI

### OpenAI's Responses API. The instructions and the rules go at `instructions`, the chat at `input`, and the text of the
### answer comes back in `output`. The service keeps what it is sent unless told otherwise, and it is told otherwise: the
### chat is kept here. A Message has one body, so an answer of more than one text is refused, and the
### call says so.

## Domain Metadata

Domain 'openai-answers' has Description 'How an OpenAI model answers a message of a chat: what the Responses API is sent and what its answer gives.'.

## Fact Types

Chat Message is put to OpenAI. *
* Chat Message is put to OpenAI iff that Chat Message awaits an answer and that Chat Message is put to Federation 'openai'.
Chat Message is put to OpenAI at Timestamp. *
* Chat Message is put to OpenAI at Timestamp iff that Chat Message is to be answered at that Timestamp and that Chat Message is put to OpenAI.

## Instance Facts

Function 'answerWithOpenAI' is backed by Federation 'openai'.
Function 'answerWithOpenAI' has callback URI '/v1/responses'.
Function 'answerWithOpenAI' is called with HTTP Method 'POST'.
Fact Type 'Chat Message is put to OpenAI' is activated by Predicate 'answerWithOpenAI'.
API 'ChatMessageIsPutToOpenAI.answerWithOpenAI' accepts Object Type 'Chat Message' as parameter.
Fact Type 'Chat Message is put to OpenAI at Timestamp' is activated by Predicate 'answerWithOpenAI'.
API 'ChatMessageIsPutToOpenAIAtTimestamp.answerWithOpenAI' accepts Object Type 'Chat Message' as parameter.
Function 'answerWithOpenAI' sends Fact Type 'Chat Message is put to AI Model' with Role 'ChatMessageIsPutToAIModel.2' to JSON Path 'model'.
Function 'answerWithOpenAI' lists Fact Type 'Chat Message is put with Message' at JSON Path 'input'.
Function 'answerWithOpenAI' orders JSON Path 'input' by Fact Type 'Message stands at Text'.
Function 'answerWithOpenAI' sends Fact Type 'Chat Message has Message Role' with Role 'ChatMessageHasMessageRole.2' to JSON Path 'input.*.role'.
Function 'answerWithOpenAI' sends Fact Type 'Message has Message Body' with Role 'MessageHasMessageBody.2' to JSON Path 'input.*.content'.
Function 'answerWithOpenAI' sends Fact Type 'Chat Message is put under Prompt' with Role 'ChatMessageIsPutUnderPrompt.2' to JSON Path 'prompt'.
Function 'answerWithOpenAI' fills JSON Path 'instructions' with Body Template '{prompt}{?#Chat Message is put under Text}\n\nEach of these rules holds of what you write:\n{#Chat Message is put under Text}{/#Chat Message is put under Text}'.
Function 'answerWithOpenAI' sends Fact Type 'Chat Message is put at Effort Level' with Role 'ChatMessageIsPutAtEffortLevel.2' to JSON Path 'reasoning.effort'.
Function 'answerWithOpenAI' fills JSON Path 'max_output_tokens' with Body Number '16000'.
Function 'answerWithOpenAI' fills JSON Path 'store' with Body Truth Value 'false'.
Function 'answerWithOpenAI' yields Fact Type 'Message answers Message' with Role 'MessageAnswersMessage.1' from JSON Path 'id'.
Function 'answerWithOpenAI' yields Fact Type 'Message has Message Body' with Role 'MessageHasMessageBody.1' from JSON Path 'id'.
Function 'answerWithOpenAI' yields Fact Type 'Message has Message Body' with Role 'MessageHasMessageBody.2' from JSON Path 'output.*.content.*.text'.
Function 'answerWithOpenAI' yields Fact Type 'Chat Message is answered until Stop Reason' with Role 'ChatMessageIsAnsweredUntilStopReason.2' from JSON Path 'status'.
Event Type 'Message answers Message' can be created by Predicate 'answerWithOpenAI'.
Event Type 'Message has Message Body' can be created by Predicate 'answerWithOpenAI'.
Event Type 'Chat Message is answered until Stop Reason' can be created by Predicate 'answerWithOpenAI'.
