# Group Chat

Group chat lets the user and **multiple** Kindroid AIs talk in the same conversation, identified by a `groupId`. The flow is a bit more manual than single-AI chat: you post the user's message, ask the API whose turn it is, then ask that AI to respond.

## Send a user message

| Method | Returns |
|---|---|
| `GroupUserMessage(groupId, message, [cancellationToken])` | nothing (blocks) |
| `GroupUserMessageAsync(groupId, message, [cancellationToken])` | `Task` |
| `GroupUserAudioMessage(groupId, audioUrl, [cancellationToken])` | nothing (blocks) |
| `GroupUserAudioMessageAsync(groupId, audioUrl, [cancellationToken])` | `Task` |

Both call `POST /groupchats-user-message`; the audio variant sends a voice message by URL instead of text (the two are mutually exclusive on the request body, `GroupUserMessageRequest`).

```vb
Await client.GroupUserMessageAsync(groupId, "Hey everyone, what are we doing this weekend?")
```

## Find out who speaks next

| Method | Returns |
|---|---|
| `GroupGetTurn(groupId, [allowUser], [cancellationToken])` | `GroupGetTurnResult` (blocks) |
| `GroupGetTurnAsync(groupId, [allowUser], [cancellationToken])` | `Task(Of GroupGetTurnResult)` |

Calls `POST /groupchats-get-turn`. `allowUser` (default `True`) controls whether the user is allowed to be picked as the next speaker.

`GroupGetTurnResult.AiId` is `Nothing` when it's the user's turn (i.e. AI generation has ended for now) — check `IsUserTurn` instead of comparing manually:

```vb
Dim turn = Await client.GroupGetTurnAsync(groupId, allowUser:=True)

If turn.IsUserTurn Then
    Console.WriteLine("Your turn to type something.")
Else
    Console.WriteLine($"{turn.AiId} is about to respond.")
End If
```

## Generate an AI's response

| Method | Returns |
|---|---|
| `GroupAiResponse(groupId, aiId, [cancellationToken])` | `String` (blocks) |
| `GroupAiResponseAsync(groupId, aiId, [cancellationToken])` | `Task(Of String)` |
| `GroupAiResponseStreamAsync(groupId, aiId, [cancellationToken])` | `IAsyncEnumerable(Of String)` — see [Streaming](Streaming) |

Calls `POST /groupchats-ai-response` for whichever `aiId` `GroupGetTurn` told you should speak next.

```vb
Dim turn = Await client.GroupGetTurnAsync(groupId)
If Not turn.IsUserTurn Then
    Dim reply = Await client.GroupAiResponseAsync(groupId, turn.AiId)
    Console.WriteLine($"[{turn.AiId}] {reply}")
End If
```

A typical group-chat loop alternates `GroupUserMessage` → `GroupGetTurn` → `GroupAiResponse` (repeating the last two until `IsUserTurn` is `True` again).

## Reset the conversation (chat break)

| Method | Returns |
|---|---|
| `GroupChatBreak(groupId, greeting, [wipeCascaded], [cancellationToken])` | nothing (blocks) |
| `GroupChatBreakAsync(groupId, greeting, [wipeCascaded], [cancellationToken])` | `Task` |

Calls `POST /groupchats-chat-break`. Same idea as single-AI `ChatBreak`: ends the current group conversation, resets short-term memory, and starts the next one with `greeting`. `wipeCascaded` (default `False`) also wipes the group's cascaded long-term memory.

## Read group chat history

| Method | Returns |
|---|---|
| `GetGroupChatMessages(groupId, [limit], [startAfterTimestamp], [cancellationToken])` | `GetChatMessagesResponse` (blocks) |
| `GetGroupChatMessagesAsync(groupId, [limit], [startAfterTimestamp], [cancellationToken])` | `Task(Of GetChatMessagesResponse)` |

Same shape as single-AI history (see [Single-AI Chat](Single-AI-Chat#read-chat-history)), just keyed by `group_id` instead of `ai_id` against the same `GET /get-chat-messages` endpoint.

## Rewind (delete) recent messages

| Method | Returns |
|---|---|
| `RewindGroupMessages(groupId, count, [cancellationToken])` | nothing (blocks) |
| `RewindGroupMessagesAsync(groupId, count, [cancellationToken])` | `Task` |

Calls `POST /rewind-messages` with `group_id` instead of `ai_id`. Unlike the single-AI version, there's no even-count requirement noted for group rewinds.

## Update group configuration

| Method | Returns |
|---|---|
| `UpdateGroupInfo(request, [cancellationToken])` | nothing (blocks) |
| `UpdateGroupInfoAsync(request, [cancellationToken])` | `Task` |

Calls `POST /groupchats-update`. Takes an `UpdateGroupInfoRequest` — only `GroupId` is required; everything else (`AiList`, `GroupName`, `GroupContext`, `GroupDirective`, `CurrentScene`) is optional and left unchanged if `Nothing`.

```vb
Dim req As New UpdateGroupInfoRequest() With {
    .GroupId = groupId,
    .GroupName = "Weekend Planning Squad",
    .AiList = New List(Of String) From {"ai_abc123", "ai_def456"}
}
Await client.UpdateGroupInfoAsync(req)
```

Full field list is in [Models Reference](Models-Reference#updategroupinforequest).
