# Getting Started

## 1. Get an API key

You'll need a Kindroid API key, which starts with the prefix `kn_`. Generate one from your Kindroid account settings. Keep it secret — anyone with this key can use your Kindroid account's API quota.

For local development, don't hardcode it. The [.NET User Secrets](https://learn.microsoft.com/aspnet/core/security/app-secrets) tool (via `Microsoft.Extensions.Configuration`) is a convenient way to keep it out of source control:

### Visual Basic

```vb
Dim builder As New ConfigurationBuilder()
builder.AddUserSecrets("<your-user-secrets-id>")
Dim config As IConfiguration = builder.Build()
Dim apiKey As String = config("Kindroid:API_KEY")

```

### C#

```csharp
var builder = new ConfigurationBuilder();
builder.AddUserSecrets("<your-user-secrets-id>");
IConfiguration config = builder.Build();
string apiKey = config["Kindroid:API_KEY"];

```

### F#

```fsharp
let builder = ConfigurationBuilder()
let config = builder.AddUserSecrets("<your-user-secrets-id>").Build()
let apiKey = config.["Kindroid:API_KEY"]

```

### C++

```cpp
ConfigurationBuilder^ builder = gcnew ConfigurationBuilder();
builder->AddUserSecrets("<your-user-secrets-id>");
IConfiguration^ config = builder->Build();
String^ apiKey = config["Kindroid:API_KEY"];

```

---

## 2. Install the library

See the [README](https://www.google.com/search?q=../../) for installation options (project reference or NuGet placeholder).

---

## 3. Create a client

### Visual Basic

```vb
Imports Kindroid.Library

Dim client As New KindroidClient(apiKey)

```

### C#

```csharp
using Kindroid.Library;

var client = new KindroidClient(apiKey);

```

### F#

```fsharp
open Kindroid.Library

let client = new KindroidClient(apiKey)

```

### C++

```cpp
using namespace Kindroid::Library;

KindroidClient^ client = gcnew KindroidClient(apiKey);

```

---

## More on the constructor

There are two constructors:

| Constructor | When to use it |
| --- | --- |
| `New(apiKey As String)` | The common case. Creates and owns its own internal `HttpClient`, which is disposed along with the client. Throws `ArgumentNullException` if `apiKey` is null/empty/whitespace. |
| `New(httpClient As HttpClient)` | For DI scenarios, connection pooling, or `IHttpClientFactory`. **You** must have already set the `Authorization: Bearer <key>` header on it, and **you** own its disposal — the client will not dispose it. |

`KindroidClient` implements `IDisposable`. Wrap it in `Using`, or dispose it explicitly when you're done:

### Visual Basic

```vb
Using client As New KindroidClient(apiKey)
    Dim reply = client.SendMessage("ai_abc123", "Hi!")
    Console.WriteLine(reply)
End Using

```

### C#

```csharp
using (var client = new KindroidClient(apiKey))
{
    var reply = client.SendMessage("ai_abc123", "Hi!");
    Console.WriteLine(reply);
}

```

### F#

```fsharp
use client = new KindroidClient(apiKey)
let reply = client.SendMessage("ai_abc123", "Hi!")
printfn "%s" reply

```

### C++

```cpp
{
    KindroidClient client(apiKey); // Stack semantics in C++/CLI automatically calls Dispose() at the end of the scope
    String^ reply = client.SendMessage("ai_abc123", "Hi!");
    Console::WriteLine(reply);
}

```

---

## 4. Send your first message

### Visual Basic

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

### C#

```csharp
string aiId = "ai_abc123"; // the ID of the Kindroid AI you want to talk to

// Blocking call - simplest for a quick script
string reply = client.SendMessage(aiId, "Hello!");
Console.WriteLine(reply);

// Or, in an async method:
// string reply = await client.SendMessageAsync(aiId, "Hello!");

```

### F#

```fsharp
let aiId = "ai_abc123" // the ID of the Kindroid AI you want to talk to

// Blocking call
let reply = client.SendMessage(aiId, "Hello!")
printfn "%s" reply

// Or, in an async block:
// let! reply = client.SendMessageAsync(aiId, "Hello!") |> Async.AwaitTask

```

### C++

```cpp
String^ aiId = "ai_abc123"; // the ID of the Kindroid AI you want to talk to

// Blocking call
String^ reply = client->SendMessage(aiId, "Hello!");
Console::WriteLine(reply);

// Or, in an async method:
// String^ reply = co_await client->SendMessageAsync(aiId, "Hello!");

```

---

## 5. Handle errors

Every non-success HTTP response from the API is surfaced as a `KindroidException`, never a generic `HttpRequestException`. Wrap calls in `Try/Catch`:

### Visual Basic

```vb
Imports Kindroid.Library.Exceptions

Try
    Dim reply = client.SendMessage(aiId, "Hello!")
Catch ex As KindroidException
    Console.WriteLine($"API error {ex.StatusCode}: {ex.Message}")
End Try

```

### C#

```csharp
using Kindroid.Library.Exceptions;

try
{
    var reply = client.SendMessage(aiId, "Hello!");
}
catch (KindroidException ex)
{
    Console.WriteLine($"API error {ex.StatusCode}: {ex.Message}");
}

```

### F#

```fsharp
open Kindroid.Library.Exceptions

try
    let reply = client.SendMessage(aiId, "Hello!")
    printfn "%s" reply
with
    | :? KindroidException as ex -> 
        printfn "API error %O: %s" ex.StatusCode ex.Message

```

### C++

```cpp
using namespace Kindroid::Library::Exceptions;

try
{
    String^ reply = client->SendMessage(aiId, "Hello!");
}
**catch (KindroidException^ ex)**
{
    Console::WriteLine("API error {0}: {1}", ex->StatusCode, ex->Message);
}

```

---

## Where next?

* [Single-AI Chat](https://www.google.com/search?q=Single-AI-Chat) — every one-on-one chat operation
* [Group Chat](https://www.google.com/search?q=Group-Chat) — multi-AI conversations
* [Streaming](https://www.google.com/search?q=Streaming) — consuming live token-by-token replies in VB.NET

## Notes on C++/CLI
1. **`gcnew` vs Stack Semantics**: On `IDisposable`, C++/CLI has a unique feature: *stack semantics for reference types*. If we declare an object without `^` and `gcnew` (example: `KindroidClient client(apiKey);`), the C++ compiler will automatically call `.Dispose()` when the object is out of scope `{ ... }`. This is the C++ way to `using` in C# or `Using` in VB.
2. **`co_await`**: For the async parts in C++, since .NET Core / .NET 5+ modern C++/CLI supports `co_await` for `Task`; just be sure the project is using C++20.
