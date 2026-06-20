# Models Reference

All request/response types live in the `Kindroid.Library.Models` namespace (`SingleAiModels.vb` and `GroupChatModels.vb`). Every property is JSON-serialized using the `JsonPropertyName` shown — case and naming differ from the VB property name, so this page is the source of truth when you need to match the API's actual JSON shape.

---

## Single-AI models

### `SendMessageRequest`

Body for `POST /send-message`.

| Property | JSON name | Type | Notes |
|---|---|---|---|
| `AiId` | `ai_id` | `String` | The AI to message. |
| `Message` | `message` | `String` | The user's message. |
| `Stream` | `stream` | `Boolean` | Set automatically by `KindroidClient` — don't set this yourself. |

### `ChatBreakRequest`

Body for `POST /chat-break`.

| Property | JSON name | Type | Notes |
|---|---|---|---|
| `AiId` | `ai_id` | `String` | The AI to reset. |
| `Greeting` | `greeting` | `String` | First message of the new conversation. |
| `WipeCascaded` | `wipe_cascaded` | `Boolean` | Default `False`. Also wipes cascaded long-term memory when `True`. |

### `ChatMessage`

A single message, as returned by `GET /get-chat-messages` (used for both single-AI and group history).

| Property | JSON name | Type | Notes |
|---|---|---|---|
| `Id` | `id` | `String` | Message ID. |
| `Sender` | `sender` | `String` | Sender identifier. |
| `SenderType` | `sender_type` | `String` | Type of the sender (e.g. user vs. AI). |
| `DisplayName` | `display_name` | `String` | Display name of the sender. |
| `Timestamp` | `timestamp` | `Long` | Unix timestamp, in **milliseconds**, of when the message was sent. |
| `Message` | `message` | `String` | The text content of the message. |
| `ImageUrls` | `image_urls` | `List(Of String)` | URLs of any images attached to the message. |
| `ImageDescription` | `image_description` | `String` | Description of attached image(s), if any. |
| `VideoDescription` | `video_description` | `String` | Description of attached video(s), if any. |
| `InternetResponse` | `internet_response` | `String` | If the message was sent with internet browsing enabled, the response retrieved from the internet. |
| `LinkUrl` | `link_url` | `String` | A URL attached to the message, if any (the AI can choose to browse it). |
| `LinkDescription` | `link_description` | `String` | Title/description of the page at `LinkUrl`, if available. |

### `PaginationInfo`

Pagination metadata accompanying a message page.

| Property | JSON name | Type | Notes |
|---|---|---|---|
| `HasMore` | `hasMore` | `Boolean` | `True` if there are more messages after this page. |
| `LastTimestamp` | `lastTimestamp` | `Long` | Timestamp of the last message in this page — pass as `startAfterTimestamp` to fetch the next page. |
| `Limit` | `limit` | `Integer` | Page size that was used. |

### `GetChatMessagesResponse`

Response envelope for `GET /get-chat-messages`.

| Property | JSON name | Type | Notes |
|---|---|---|---|
| `Messages` | `messages` | `List(Of ChatMessage)` | Messages in this page. |
| `Pagination` | `pagination` | `PaginationInfo` | Pagination metadata for this page. |

### `RewindMessagesRequest`

Body for `POST /rewind-messages`.

| Property | JSON name | Type | Notes |
|---|---|---|---|
| `AiId` | `ai_id` | `String?` | The AI to rewind. Mutually exclusive with `GroupId`. Omitted from JSON when `Nothing`. |
| `GroupId` | `group_id` | `String?` | The group chat to rewind. Mutually exclusive with `AiId`. Omitted from JSON when `Nothing`. |
| `Count` | `count` | `Integer` | Number of most-recent messages to remove (≥ 1; must be even for single-AI rewinds). |

### `UpdateAiInfoRequest`

Body for `POST /update-info`. Only `AiId` is required — every other field is optional and, when left `Nothing`, is omitted from the JSON body entirely (so the server leaves that field unchanged).

| Property | JSON name | Type | Notes |
|---|---|---|---|
| `AiId` | `ai_id` | `String` | **Required.** The AI to update. |
| `AiName` | `ai_name` | `String?` | New name for the AI. |
| `AiGender` | `ai_gender` | `String?` | New gender for the AI. |
| `AiBackstory` | `ai_backstory` | `String?` | New backstory. |
| `AiMemory` | `ai_memory` | `String?` | New key memories. |
| `AiDirective` | `ai_directive` | `String?` | New response directive. |
| `AiExampleMessage` | `ai_example_message` | `String?` | New example message. |
| `AiAdditionalContext` | `ai_additional_context` | `String?` | New additional context. |
| `CurrentScene` | `current_scene` | `String?` | The AI's most current scene. |
| `UserName` | `user_name` | `String?` | Name the AI should use to address the user. |
| `UserGender` | `user_gender` | `String?` | Gender the AI should use to address the user. |

---

## Group chat models

### `GroupUserMessageRequest`

Body for `POST /groupchats-user-message`.

| Property | JSON name | Type | Notes |
|---|---|---|---|
| `GroupId` | `group_id` | `String` | The group chat to send the message to. |
| `Message` | `message` | `String?` | Text message. Mutually exclusive with `AudioUrl`. Omitted from JSON when `Nothing`. |
| `AudioUrl` | `audio_url` | `String?` | URL of a voice message. Mutually exclusive with `Message`. Omitted from JSON when `Nothing`. |

### `GroupGetTurnRequest`

Body for `POST /groupchats-get-turn`.

| Property | JSON name | Type | Notes |
|---|---|---|---|
| `GroupId` | `group_id` | `String` | The group chat to get the turn for. |
| `AllowUser` | `allow_user` | `Boolean` | Whether the user is allowed to take the next turn. |

### `GroupGetTurnResult`

Result of `POST /groupchats-get-turn`. Not a JSON-serialized request — this is constructed client-side from the raw response body.

| Property | Type | Notes |
|---|---|---|
| `AiId` | `String` (read-only) | The AI whose turn it is, or `Nothing` when the response body was empty (the user's turn). Set via the constructor `New(aiId As String)`. |
| `IsUserTurn` | `Boolean` (read-only, computed) | `True` when `AiId Is Nothing` — i.e. it's the user's turn and AI generation has ended. |

### `GroupAiResponseRequest`

Body for `POST /groupchats-ai-response`.

| Property | JSON name | Type | Notes |
|---|---|---|---|
| `GroupId` | `group_id` | `String` | The group chat. |
| `AiId` | `ai_id` | `String` | The AI that should respond. |
| `Stream` | `stream` | `Boolean` | Set automatically by `KindroidClient` — don't set this yourself. |

### `GroupChatBreakRequest`

Body for `POST /groupchats-chat-break`.

| Property | JSON name | Type | Notes |
|---|---|---|---|
| `GroupId` | `group_id` | `String` | The group chat to reset. |
| `Greeting` | `greeting` | `String` | First message of the new conversation. |
| `WipeCascaded` | `wipe_cascaded` | `Boolean` | Default `False`. Also wipes the group's cascaded long-term memory when `True`. |

### `UpdateGroupInfoRequest`

Body for `POST /groupchats-update`. Only `GroupId` is required — every other field is optional and, when left `Nothing`, is omitted from the JSON body entirely.

| Property | JSON name | Type | Notes |
|---|---|---|---|
| `GroupId` | `group_id` | `String` | **Required.** The group chat to update. |
| `AiList` | `ai_list` | `List(Of String)?` | The AI IDs in the group roster. At least one, when provided. |
| `GroupName` | `group_name` | `String?` | New name for the group. |
| `GroupContext` | `group_context` | `String?` | New context for the group. |
| `GroupDirective` | `group_directive` | `String?` | New response directive applying to all AIs in the group. |
| `CurrentScene` | `current_scene` | `String?` | The group's most current scene. |

---

## Exceptions

### `KindroidException`

See [Error Handling](Error-Handling) for the full write-up.

| Property | Type | Notes |
|---|---|---|
| `StatusCode` | `Integer` | The HTTP status code returned by the API. |
| `ResponseBody` | `String` | The raw response body returned by the API. |
