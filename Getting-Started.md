# Getting Started

## 1. Get an API key

You'll need a Kindroid API key, which starts with the prefix `kn_`. Generate one from your Kindroid account settings. Keep it secret — anyone with this key can use your Kindroid account's API quota.

For local development, don't hardcode it. The [.NET User Secrets](https://learn.microsoft.com/aspnet/core/security/app-secrets) tool (via `Microsoft.Extensions.Configuration`) is a convenient way to keep it out of source control:

```vb
Dim builder As New ConfigurationBuilder()
builder.AddUserSecrets("<your-user-secrets-id>")
Dim config As IConfiguration = builder.Build()
Dim apiKey As String = config("Kindroid:API_KEY")
```

## 2. Install the library

See the [README](../../) for installation options (project reference or NuGet placeholder).

## 3. Create a client

```vb
Imports Kindroid.Library

Dim client As New KindroidClient(apiKey)
```

There are two constructors:

| Constructor | When to use it |
|---|---|
| `New(apiKey As String)` | The common case. Creates and owns its own internal `HttpClient`, which is disposed along with the client. Throws `ArgumentNullException` if `apiKey` is null/empty/whitespace. |
| `New(httpClient As HttpClient)` | For DI scenarios, connection pooling, or `IHttpClientFactory`. **You** must have already set the `Authorization: Bearer <key>` header on it, and **you** own its disposal — the client will not dispose it. |

`KindroidClient` implements `IDisposable`. Wrap it in `Using`, or dispose it explicitly when you're done:

```vb
Using client As New KindroidClient(apiKey)
    Dim reply = client.SendMessage("ai_abc123", "Hi!")
    Console.WriteLine(reply)
End Using
```

## 4. Send your first message

```vb
Dim aiId As String = "ai_abc123" ' the ID of the Kindroid AI you want to talk to

' Blocking call - simplest for a quick script
Dim reply As String = client.SendMessage(aiId, "Hello!")
Console.WriteLine(reply)
```

Or, in an `Async Function`:

```vb
Dim reply As String = Await client.SendMessageAsync(aiId, "Hello!")
```

## 5. Handle errors

Every non-success HTTP response from the API is surfaced as a `KindroidException`, never a generic `HttpRequestException`. Wrap calls in `Try/Catch`:

```vb
Imports Kindroid.Library.Exceptions

Try
    Dim reply = client.SendMessage(aiId, "Hello!")
Catch ex As KindroidException
    Console.WriteLine($"API error {ex.StatusCode}: {ex.Message}")
End Try
```

See [Error Handling](Error-Handling) for the full status-code table.

## Where next?

- [Single-AI Chat](Single-AI-Chat) — every one-on-one chat operation
- [Group Chat](Group-Chat) — multi-AI conversations
- [Streaming](Streaming) — consuming live token-by-token replies in VB.NET
