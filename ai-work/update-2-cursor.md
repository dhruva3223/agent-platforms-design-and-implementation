# Message processing flow
_Exported on 09/12/2026 at 15:07:38 GMT+5:30 from Grok Build (3.33.23)_

---

**User**

Trace what happens when a user sends this message:
"Summarise what we discussed yesterday."
Follow the request from the API endpoint until the response is streamed back.

Show me:
- Which files handle the request, business logic and agent execution.
- Where user identity comes from.
- How conversation history is read and saved.
- What gets sent to the LLM and how the response is streamed.
- How the agent uses the LLM, memory and retrieval gateways instead of accessing them directly.
- add your findings too while you explore

Show the flow in order with actual file paths and function names. Also explain why these gateways are used and what trade-offs they bring.
Stick to the code. Keep it clear and concise. Be specific and on point and crisp. Help me understand, dont code.

---

**Grok Build**

I'll trace that message through the agentic chat path, from the API entry point through identity, memory, the LLM call, and the streamed response.

The chat server and Strands agent are in place. Next I’ll follow identity, memory, and the gateway clients to see which of them this message actually touches.

This message is streamed from `POST /stream`. The agent sends only that sentence to Claude Sonnet through the LiteLLM proxy. Yesterday's conversation is never loaded, and the memory and retrieval gateways are never called.

```mermaid
sequenceDiagram
    participant Client
    participant MW as Middleware
    participant Stream as server.stream
    participant Ctrl as create_stream
    participant Agent as invoke_stream
    participant Strands as Agent.stream_async
    participant Proxy as LiteLLM /v1
    participant Conv as convert_chunks_to_events

    Client->>MW: POST /api/agentic-chat/stream
    MW->>MW: strip prefix, verify JWT, store caller
    MW->>Stream: AgenticRequest
    Stream->>Ctrl: create_stream(request)
    Ctrl->>Agent: invoke_stream(request)
    Agent->>Strands: stream_async("Summarise what we discussed yesterday.")
    Strands->>Proxy: chat completion, Sonnet model id
    Proxy-->>Strands: provider chunks
    Strands-->>Agent: event and message chunks
    Agent->>Conv: convert_chunks_to_events
    Conv-->>Stream: StreamEvent
    Stream-->>Client: SSE event line plus data line
```

## Who handles it

| Layer | File | Function |
|---|---|---|
| HTTP | `src/agentic_platform/agent/agentic_chat/server.py` | `stream`, inner `event_generator` |
| Middleware | `src/agentic_platform/core/middleware/configure_middleware.py` | `configuration_server_middleware` |
| Business logic | `src/agentic_platform/agent/agentic_chat/controller/agentic_chat_controller.py` | `create_stream` |
| Agent | `src/agentic_platform/agent/agentic_chat/agent/agentic_chat_agent.py` | `StrandsAgenticChatAgent.invoke_stream` |
| Stream mapping | `src/agentic_platform/agent/agentic_chat/streaming/strands_converter.py` | `StrandsStreamingConverter.convert_chunks_to_events` |

The controller holds one `StrandsAgenticChatAgent` for the life of the process. `create_stream` only forwards the async generator. There is no session lookup, prompt assembly, or save step in that file.

## 1. The request enters

FastAPI parses the body as `AgenticRequest` in `src/agentic_platform/core/models/api_models.py`. The message is a `Message` whose first text block is `Summarise what we discussed yesterday.` If the client omits `session_id`, `Field(default_factory=uuid4)` creates a new one during parsing.

Middleware is a stack, so the last one added runs first:

1. `CORSMiddleware` allows the call.
2. `PathTransformMiddleware.dispatch` strips `/api/agentic-chat`, so the route that matches is `/stream`.
3. `AuthMiddleware.dispatch` identifies the caller, unless `ENVIRONMENT` is `agentcore`. That environment skips this middleware entirely.
4. `RequestContextMiddleware.dispatch` copies `request.state.auth` into context variables.

Then `server.stream` runs. `@handle_exceptions` wraps the function that returns the `StreamingResponse`. Failures inside the generator happen after that return, and the generator itself turns them into an `error` SSE event.

## 2. Where identity comes from

`AuthMiddleware.authenticate_request` reads `Authorization: Bearer <jwt>`, and `CognitoTokenVerifier.validate_token` checks the signature against the Cognito JWKS (`RS256`, audience check off). `CognitoTokenAuthConverter.convert_token` branches on `client_id`:

- A user token becomes `UserAuth`. `user_id` is the JWT `sub`. Username, email, and groups come from the same payload. `AgenticPlatformAuth.from_user` sets `type="user"`.
- A machine token becomes `ServiceAuth`. The id is the `X-Service-ID` header, or `client_id` if that header is absent.

`store_auth_result` puts that object on `request.state.auth` and a smaller dict on `request.state.user`. `RequestContextMiddleware` then calls `set_auth_context` and, when a bearer header is present, `set_auth_token`. Later code can read them with `get_auth_context()` and `get_auth_token()` in `src/agentic_platform/core/context/request_context.py` without the handler passing them down.

In `ENVIRONMENT=local`, the same middleware skips verification and stores a fixed user, `test-user-123`. In `agentcore`, no auth object is stored in this process.

`invoke_stream` never calls `get_auth_context()`. The identity is available for the rest of the request and then unused.

## 3. History is not read or saved

`invoke_stream` takes the current text and nothing else:

```65:71:src/agentic_platform/agent/agentic_chat/agent/agentic_chat_agent.py
    async def invoke_stream(self, request: AgenticRequest) -> AsyncGenerator[StreamEvent, None]:
        """Invoke the Strands agent with streaming support using async iterator."""        
        converter = StrandsStreamingConverter(request.session_id)
        text_content = request.message.get_text_content()
        
        try:
            async for event in self.agent.stream_async(text_content.text):
```

`Message.get_text_content()` returns the first content block whose type is `text`. `session_id` is copied onto stream events and then dropped. Nothing calls `MemoryGatewayClient.get_session_context` or `upsert_session_context`.

The prompt file agrees with that behavior, and it is also unused. `AgenticChatPrompt` in `prompt/agentic_chat_prompt.py` says the assistant does not retain information across chats. `Agent(...)` is constructed with a model and the calculator tool only, so that system prompt is never sent. Its `model_id` is Haiku. The live agent uses Sonnet.

The memory service that would own history is a separate process:

- `MemoryGatewayClient.get_session_context` posts to `{MEMORY_GATEWAY_ENDPOINT}/get-session-context` and forwards the bearer token from the context variable.
- `GetSessionContextController.get_session_context` replaces any `user_id` in the body with `get_caller_user_id()`, which reads the verified user and returns 403 if there is none.
- `PGMemoryClient.get_session_context` selects rows from `session_context` where `session_id` and `user_id` match, newest `created_at` first. The row's `messages` column is JSON. There is no "yesterday" filter.
- `UpsertSessionContextController.upsert_session_context` stamps the same caller id, and the Postgres upsert updates a row only when `user_id` already matches. A conflicting owner becomes `PermissionError`, then HTTP 403.

`MEMORY_PROVIDER=bedrock_agentcore` swaps in `BedrockAgentCoreMemoryClient`. The agent code does not change. This request never reaches that switch.

A new `session_id` on every call would also miss an older session, even if the agent started loading history. The client has to send the same id back.

## 4. What reaches the LLM, and how tokens come back

At process start, `StrandsAgenticChatAgent.__init__` calls `LLMGatewayClient.get_client_info()`, which returns `LiteLLMClientInfo` from environment variables: `api_key` is `LITELLM_KEY`, and `api_endpoint` is `LITELLM_API_ENDPOINT` plus `/v1` (default `http://localhost:4000/v1`).

That info builds a Strands `OpenAIModel`:

- `model_id` is `anthropic.claude-sonnet-4-20250514-v1:0` (`SONNET_LITELLM_MODEL_ID` in `core/models/model_config.py`)
- `base_url` is the proxy `/v1`
- `timeout` is 30 seconds
- the only tool is `strands_tools.calculator`

`stream_async` is given the one string. Strands builds the chat-completion body and calls the proxy. In `service/litellm_gateway/litellm_config.yaml`, that model name is routed to `bedrock/converse/us.anthropic.claude-sonnet-4-20250514-v1:0`. The agent process does not hold Bedrock credentials and does not call `LLMGatewayClient.chat_invoke` or `chat_invoke_stream_async`. Those methods are the other way to talk to the same proxy, using an `LLMRequest` with a system prompt and a message list. This path lets Strands form the payload.

Chunks come back through `convert_chunks_to_events`:

| Strands chunk | Platform event |
|---|---|
| `event.messageStart` | `StartEvent` |
| `event.contentBlockStart` | `ContentBlockStart` (`text` or `tool_call`) |
| `event.contentBlockDelta` with `text` | `TextDeltaEvent` |
| `event.contentBlockDelta` with `toolUse` | `ToolCallDeltaEvent` |
| `event.contentBlockStop` | `ContentBlockEnd` |
| `event.messageStop` | `DoneEvent`, `metadata.stop_reason` set from `stopReason` |
| `event.metadata` | dropped |
| `message` with a tool use or tool result | `ToolCallEvent` or `ToolResultEvent` |

`event_generator` writes each event as Server-Sent Events. The event name is `stream_event.type.value`, and the data line is `model_dump(mode='json')`. The response media type is `text/event-stream`.

For this sentence the usual sequence is `start`, `content_block_start`, one or more `text_delta`, `content_block_end`, `done`. The calculator is registered, so a tool call is possible. A summary question gives the model no arithmetic to do. An exception inside `stream_async` becomes an `ErrorEvent` with the same `session_id`.

Nothing writes the user turn or the assistant text back to a store.

## 5. How the gateways are meant to be used

Each gateway is a small HTTP service. Agents call a client in `core/client/` and pass platform models. The service owns the credentials and the backend.

| Gateway | Client call | What this request does |
|---|---|---|
| LLM | `LLMGatewayClient.get_client_info()` | Uses the proxy URL and key. Strands calls `/v1/chat/completions` itself. |
| Memory | `MemoryGatewayClient.get_session_context` / `upsert_session_context` | No call. |
| Retrieval | `RetrievalGatewayClient.retrieve` | No call. The only tool is the calculator. |

The retrieval client posts a `VectorSearchRequest` to `{RETRIEVAL_GATEWAY_ENDPOINT}/retrieve` and attaches the same bearer token. The retrieval server's `retrieve` handler expects a `RetrieveRequest` whose field is `vectorsearch_request`, then `RetrieveController.retrieve` calls `VectorSearchClient`. The shared helper `retrieve_and_answer` in `src/agentic_platform/tool/retrieval/retrieval_tool.py` is the agent-side wrapper, and it is not on this agent's tool list. The RAG agent searches Bedrock with `boto3` inside `search_knowledge_base`, which is the direct access this layout is built to avoid.

**Why the hop exists.** The agent stays a thin FastAPI process with a framework behind it. Bedrock keys, Postgres, and the vector store sit in the gateway. Memory ignores a `user_id` sent in the body and scopes rows to the verified caller. `MEMORY_PROVIDER` can move storage to AgentCore without an agent change. LiteLLM is the single place that maps a model name onto a Bedrock Converse model.

**What that costs.** Every memory or retrieval call is another network hop, with a 7-second client timeout. The LLM path has two styles: Strands with a proxy address, or `LLMGatewayClient.chat_invoke` with platform messages. This agent uses the first, so the platform request converter, the user-token header, and `AgenticChatPrompt` are all skipped. The caller's JWT is verified here and then not forwarded. The proxy sees `LITELLM_KEY`. Identity, `session_id`, and the memory tables are in place for a conversation summary, and this handler never joins them.

