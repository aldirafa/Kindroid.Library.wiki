# Single-AI Chat

These methods cover one-on-one conversations between the calling user and a single Kindroid AI, identified by its `aiId`.

## Send a message

| Method | Returns |
|---|---|
| `SendMessage(aiId, message, [cancellationToken])` | `String` (blocks until the full reply arrives) |
| `SendMessageAsync(aiId, message, [cancellationToken])` | `Task(Of String)` |
| `SendMessageStreamAsync(aiId, message, [cancellationToken])` | `IAsyncEnumerable(Of String)` — see [Streaming](Streaming) |

Calls `POST /send-message` under the hood.

### Visual Basic

```vb
' Synchronous
Dim reply As String = client.SendMessage(aiId, "What's your favorite color?")

' Async
Dim reply As String = Await client.SendMessageAsync(aiId, "What's your favorite color?")
```

### C#

```csharp
// Synchronous
string reply = client.SendMessage(aiId, "What's your favorite color?");

// Async
string reply = await client.SendMessageAsync(aiId, "What's your favorite color?");
```

### F#

```fsharp
// Synchronous
let reply = client.SendMessage(aiId, "What's your favorite color?")

// Async
let! reply = client.SendMessageAsync(aiId, "What's your favorite color?") |> Async.AwaitTask
```

### C++

```cpp
// Synchronous
String^ reply = client->SendMessage(aiId, "What's your favorite color?");

// Async (Requires C++20 / cliext)
String^ reply = co_await client->SendMessageAsync(aiId, "What's your favorite color?");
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

### Visual Basic

```vb
Await client.ChatBreakAsync(aiId, greeting:="Hey, good to see you again!", wipeCascaded:=False)
```

### C#

```csharp
await client.ChatBreakAsync(aiId, greeting: "Hey, good to see you again!", wipeCascaded: false);
```

### F#

```fsharp
let! _ = client.ChatBreakAsync(aiId, greeting = "Hey, good to see you again!", wipeCascaded = false) |> Async.AwaitTask
```

### C++

```cpp
co_await client->ChatBreakAsync(aiId, "Hey, good to see you again!", false, System::Threading::CancellationToken::None);
```

## Read chat history

| Method | Returns |
|---|---|
| `GetChatMessages(aiId, [limit], [startAfterTimestamp], [cancellationToken])` | `GetChatMessagesResponse` (blocks) |
| `GetChatMessagesAsync(aiId, [limit], [startAfterTimestamp], [cancellationToken])` | `Task(Of GetChatMessagesResponse)` |

Calls `GET /get-chat-messages?ai_id=...`.

- `limit` — page size, 1–100, defaults to 50 (server-side default; the parameter itself is optional and just omitted from the query string if not supplied).
- `startAfterTimestamp` — pagination cursor; pass the previous page's `Pagination.LastTimestamp` to get the next page.

### Visual Basic

```vb
Dim page1 = Await client.GetChatMessagesAsync(aiId, limit:=50)

For Each msg In page1.Messages
    Console.WriteLine($"[{msg.Sender}] {msg.Message}")
Next

If page1.Pagination.HasMore Then
    Dim page2 = Await client.GetChatMessagesAsync(aiId, limit:=50, startAfterTimestamp:=page1.Pagination.LastTimestamp)
End If
```

### C#

```csharp
var page1 = await client.GetChatMessagesAsync(aiId, limit: 50);

foreach (var msg in page1.Messages)
{
    Console.WriteLine($"[{msg.Sender}] {msg.Message}");
}

if (page1.Pagination.HasMore)
{
    var page2 = await client.GetChatMessagesAsync(aiId, limit: 50, startAfterTimestamp: page1.Pagination.LastTimestamp);
}
```

### F#

```fsharp
let! page1 = client.GetChatMessagesAsync(aiId, limit = 50) |> Async.AwaitTask

for msg in page1.Messages do
    printfn "[%s] %s" msg.Sender msg.Message

if page1.Pagination.HasMore then
    let! page2 = client.GetChatMessagesAsync(aiId, limit = 50, startAfterTimestamp = page1.Pagination.LastTimestamp) |> Async.AwaitTask
    ()
```

### C++

```cpp
GetChatMessagesResponse^ page1 = co_await client->GetChatMessagesAsync(aiId, 50, System::Nullable<Int64>(), System::Threading::CancellationToken::None);

for each (ChatMessage^ msg in page1->Messages)
{
    Console::WriteLine("[{0}] {1}", msg->Sender, msg->Message);
}

if (page1->Pagination->HasMore)
{
    GetChatMessagesResponse^ page2 = co_await client->GetChatMessagesAsync(aiId, 50, page1->Pagination->LastTimestamp, System::Threading::CancellationToken::None);
}
```

See [Models Reference](Models-Reference) for every field on `ChatMessage`, `PaginationInfo`, and `GetChatMessagesResponse` (image/video descriptions, attached links, etc.).

## Rewind (delete) recent messages

| Method | Returns |
|---|---|
| `RewindMessages(aiId, count, [cancellationToken])` | nothing (blocks) |
| `RewindMessagesAsync(aiId, count, [cancellationToken])` | `Task` |

Calls `POST /rewind-messages`. Removes the `count` most-recent messages from the conversation.

> For single-AI rewinds, `count` must be **even** — it removes whole user/AI exchanges, not individual messages.

### Visual Basic .NET

```vb
Await client.RewindMessagesAsync(aiId, count:=2) ' removes the last user message + AI reply
```

### C#

```csharp
await client.RewindMessagesAsync(aiId, count: 2); // removes the last user message + AI reply
```

### F#

```fsharp
let! _ = client.RewindMessagesAsync(aiId, count = 2) |> Async.AwaitTask // removes the last user message + AI reply
```

### C++

```cpp
co_await client->RewindMessagesAsync(aiId, 2, System::Threading::CancellationToken::None); // removes the last user message + AI reply
```

## Update the AI's persona / configuration

| Method | Returns |
|---|---|
| `UpdateAiInfo(request, [cancellationToken])` | nothing (blocks) |
| `UpdateAiInfoAsync(request, [cancellationToken])` | `Task` |

Calls `POST /update-info`. Takes an `UpdateAiInfoRequest` — only `AiId` is required; every other field is optional, and any field you leave `Nothing` is left unchanged on the server.

### Visual Basic

```vb
Dim req As New UpdateAiInfoRequest() With {
    .AiId = aiId,
    .AiBackstory = "A retired astronaut who now runs a coffee shop.",
    .CurrentScene = "Sitting behind the counter on a slow Tuesday afternoon."
}
Await client.UpdateAiInfoAsync(req)
```

### C#

```csharp
var req = new UpdateAiInfoRequest
{
    AiId = aiId,
    AiBackstory = "A retired astronaut who now runs a coffee shop.",
    CurrentScene = "Sitting behind the counter on a slow Tuesday afternoon."
};
await client.UpdateAiInfoAsync(req);
```

### F#

```fsharp
let req = UpdateAiInfoRequest(
            AiId = aiId, 
            AiBackstory = "A retired astronaut who now runs a coffee shop.", 
            CurrentScene = "Sitting behind the counter on a slow Tuesday afternoon."
          )
let! _ = client.UpdateAiInfoAsync(req) |> Async.AwaitTask
```

### C++

```cpp
UpdateAiInfoRequest^ req = gcnew UpdateAiInfoRequest();
req->AiId = aiId;
req->AiBackstory = "A retired astronaut who now runs a coffee shop.";
req->CurrentScene = "Sitting behind the counter on a slow Tuesday afternoon.";

co_await client->UpdateAiInfoAsync(req, System::Threading::CancellationToken::None);
```

Full field list (name, gender, backstory, key memories, response directive, example message, additional context, current scene, the user's name/gender as the AI should address them) is in [Models Reference](Models-Reference#updateaiinforequest).
