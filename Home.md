# Kindroid.Library Wiki

Welcome! This wiki documents **Kindroid.Library**, a VB.NET client for the [Kindroid AI](https://kindroid.ai) public REST API.

The whole library is a single class, `KindroidClient`, with one method group per API capability. Every operation comes in up to three flavors:

| Flavor | Returns | When to use it |
|---|---|---|
| **Synchronous** (e.g. `SendMessage`) | The plain result | Console scripts, quick tests, code that can't `Await` |
| **Async** (e.g. `SendMessageAsync`) | `Task` / `Task(Of T)` | Almost everywhere — ASP.NET, services, normal app code |
| **Streaming** (e.g. `SendMessageStreamAsync`) | `IAsyncEnumerable(Of String)` | When you want to display the reply as it's generated, token by token |

## Where to start

- New to the library? → **[Getting Started](Getting-Started)**
- Talking to a single Kindroid AI? → **[Single-AI Chat](Single-AI-Chat)**
- Building a multi-AI group conversation? → **[Group Chat](Group-Chat)**
- Want to stream replies live? → **[Streaming](Streaming)**
- Need to know what errors look like? → **[Error Handling](Error-Handling)**
- Looking up a specific request/response field? → **[Models Reference](Models-Reference)**

## Project layout

| File | Contains |
|---|---|
| `KindroidClient.vb` | The client itself — every public method that talks to the API |
| `KindroidException.vb` | The exception type thrown for any non-success HTTP response |
| `SingleAiModels.vb` | Request/response DTOs for single-AI endpoints |
| `GroupChatModels.vb` | Request/response DTOs for group-chat endpoints |
| `StreamingHelper.vb` | Internal helper that turns a streaming HTTP response into an `IAsyncEnumerable(Of String)` |

## Design notes worth knowing up front

- **Base URL** is hardcoded to `https://api.kindroid.ai/v1`.
- **Auth** is a single `Authorization: Bearer <kn_...>` header, set once in the `KindroidClient` constructor.
- **Streaming is channel-based**: each streaming method spins up a background `Task`, reads the HTTP response as it arrives, and pushes text chunks into a `System.Threading.Channels.Channel(Of String)`. The method itself returns `ch.Reader.ReadAllAsync(...)` immediately — see [Streaming](Streaming) for the full picture.
- **VB.NET has no `Await foreach`.** Anywhere this library (or your own code) needs to consume an `IAsyncEnumerable(Of String)`, it uses the manual `GetAsyncEnumerator()` + `MoveNextAsync()` + `Try/Finally DisposeAsync()` pattern instead.
- **One exception type for everything**: any non-2xx response from the API surfaces as a `KindroidException`, never a raw `HttpRequestException`.
