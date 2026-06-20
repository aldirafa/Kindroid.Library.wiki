# Error Handling

Every method on `KindroidClient` throws `Kindroid.Library.Exceptions.KindroidException` when the API responds with a non-success HTTP status. You will never see a raw `HttpRequestException` bubble up from a failed API call — only connectivity-level failures (DNS, TLS, timeouts, etc.) would surface as something else.

## `KindroidException`

| Member | Type | Description |
|---|---|---|
| `StatusCode` | `Integer` | The HTTP status code returned by the API. |
| `ResponseBody` | `String` | The raw response body returned by the API (may be empty if the body couldn't be read). |
| `Message` | `String` (inherited) | A human-readable message combining the status code, a short description, and the response body, e.g. `Kindroid API Error 404 (Not Found - The AI or group was not found :{"error":"..."})`. |

Two constructors are available: `New(statusCode, responseBody)` and `New(statusCode, responseBody, innerException)` (the latter for wrapping a lower-level exception, though the library itself only ever uses the first).

## Status code → description mapping

The exception's message includes a short, friendly description baked in for these statuses:

| Status | Description |
|---|---|
| `400` | Bad Request |
| `401` | Unauthorized - Check your API Key |
| `403` | Forbidden - Have you subscribed? |
| `404` | Not Found - The AI or group was not found |
| `429` | Too Many Requests - You have exceeded your rate limit |
| `500` | Internal Server Error |
| *anything else* | Unknown Error |

This mapping lives in `KindroidException.BuildMessage` and is purely for a friendlier `Message` string — `StatusCode` always carries the real numeric code regardless of whether it's in this table.

## Catching it

```vb
Imports Kindroid.Library.Exceptions

Try
    Dim reply = Await client.SendMessageAsync(aiId, "Hello!")
Catch ex As KindroidException
    Select Case ex.StatusCode
        Case 401
            Console.WriteLine("Your API key looks wrong or expired.")
        Case 429
            Console.WriteLine("Slow down - you're being rate limited.")
        Case Else
            Console.WriteLine($"API error {ex.StatusCode}: {ex.Message}")
    End Select
End Try
```

## In a streaming context

Streaming methods (`SendMessageStreamAsync`, `GroupAiResponseStreamAsync`) still throw `KindroidException` for API-level failures — but since the request is made on a background task, the exception surfaces from your **consuming loop** (specifically, from a `MoveNextAsync()` call), not from the call that returns the `IAsyncEnumerable(Of String)` itself. Wrap the whole consuming loop in `Try/Catch`, not just the initial call. See [Streaming](Streaming) for a full example.
