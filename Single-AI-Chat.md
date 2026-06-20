# Single-AI Chat

These methods cover one-on-one conversations between the calling user and a single Kindroid AI, identified by its `aiId`.

## Send a message

| Method | Returns |
|---|---|
| `SendMessage(aiId, message, [cancellationToken])` | `String` (blocks until the full reply arrives) |
| `SendMessageAsync(aiId, message, [cancellationToken])` | `Task(Of String)` |
| `SendMessageStreamAsync(aiId, message, [cancellationToken])` | `IAsyncEnumerable(Of String)` — see [Streaming](Streaming) |

Calls `POST /send-message` under the hood.

```vb
' Synchronous
Dim reply As String = client.SendMessage(aiId, "What's your favorite color?")

' Async
Dim reply As String = Await client.SendMessageAsync(aiId, "What's your favorite color?")
```

For the streaming variant, see the dedicated [Streaming](Streaming) page — consuming `IAsyncEnumerable(Of String)` in VB.NET needs a manual enumerator loop.

All three throw `KindroidException` if the API returns a non-success status.

## Reset the conversation (chat break)

| Method | Returns |
|---|---|
| `ChatBreak(aiId, greeting, [wipeCascaded], [cancellationToken])` | nothing (blocks) |
| `ChatBreakAsync(aiId, greeting, [wipeCascaded], [cancellationToken])` | `Task` |

Calls `POST /chat-break`. Ends the current conversation and resets the AI's short-term memory, starting the next conversation with `greeting` as its opening line.

- `wipeCascaded` (default `False`) — also wipes the AI's cascaded **long-term** memory, not just short-term.

```vb
Await client.ChatBreakAsync(aiId, greeting:="Hey, good to see you again!", wipeCascaded:=False)
```

## Read chat history

| Method | Returns |
|---|---|
| `GetChatMessages(aiId, [limit], [startAfterTimestamp], [cancellationToken])` | `GetChatMessagesResponse` (blocks) |
| `GetChatMessagesAsync(aiId, [limit], [startAfterTimestamp], [cancellationToken])` | `Task(Of GetChatMessagesResponse)` |

Calls `GET /get-chat-messages?ai_id=...`.

- `limit` — page size, 1–100, defaults to 50 (server-side default; the parameter itself is optional and just omitted from the query string if not supplied).
- `startAfterTimestamp` — pagination cursor; pass the previous page's `Pagination.LastTimestamp` to get the next page.

```vb
Dim page1 = Await client.GetChatMessagesAsync(aiId, limit:=50)

For Each msg In page1.Messages
    Console.WriteLine($"[{msg.Sender}] {msg.Message}")
Next

If page1.Pagination.HasMore Then
    Dim page2 = Await client.GetChatMessagesAsync(aiId, limit:=50, startAfterTimestamp:=page1.Pagination.LastTimestamp)
End If
```

See [Models Reference](Models-Reference) for every field on `ChatMessage`, `PaginationInfo`, and `GetChatMessagesResponse` (image/video descriptions, attached links, etc.).

## Rewind (delete) recent messages

| Method | Returns |
|---|---|
| `RewindMessages(aiId, count, [cancellationToken])` | nothing (blocks) |
| `RewindMessagesAsync(aiId, count, [cancellationToken])` | `Task` |

Calls `POST /rewind-messages`. Removes the `count` most-recent messages from the conversation.

> For single-AI rewinds, `count` must be **even** — it removes whole user/AI exchanges, not individual messages.

```vb
Await client.RewindMessagesAsync(aiId, count:=2) ' removes the last user message + AI reply
```

## Update the AI's persona / configuration

| Method | Returns |
|---|---|
| `UpdateAiInfo(request, [cancellationToken])` | nothing (blocks) |
| `UpdateAiInfoAsync(request, [cancellationToken])` | `Task` |

Calls `POST /update-info`. Takes an `UpdateAiInfoRequest` — only `AiId` is required; every other field is optional, and any field you leave `Nothing` is left unchanged on the server.

```vb
Dim req As New UpdateAiInfoRequest() With {
    .AiId = aiId,
    .AiBackstory = "A retired astronaut who now runs a coffee shop.",
    .CurrentScene = "Sitting behind the counter on a slow Tuesday afternoon."
}
Await client.UpdateAiInfoAsync(req)
```

Full field list (name, gender, backstory, key memories, response directive, example message, additional context, current scene, the user's name/gender as the AI should address them) is in [Models Reference](Models-Reference#updateaiinforequest).
