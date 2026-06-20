# Streaming

Two methods return a live, token-by-token stream of the reply instead of waiting for the whole thing:

- `KindroidClient.SendMessageStreamAsync(aiId, message, [cancellationToken])`
- `KindroidClient.GroupAiResponseStreamAsync(groupId, aiId, [cancellationToken])`

Both return `IAsyncEnumerable(Of String)`, where each item is a chunk of text as it arrives from the server. Internally they're nearly identical, so this page covers them together.

## The problem: VB.NET has no `Await foreach`

C# 8 added `await foreach` specifically for consuming `IAsyncEnumerable(Of T)`. VB.NET never got an equivalent syntax. Every streaming consumer in this library — and every consumer you write against it — has to fall back to the **manual enumerator pattern**:

```vb
Dim enumerator = client.SendMessageStreamAsync(aiId, message).GetAsyncEnumerator()
Try
    While Await enumerator.MoveNextAsync()
        Dim chunk As String = enumerator.Current
        Console.Write(chunk)
    End While
Finally
    Await enumerator.DisposeAsync()
End Try
```

This is exactly what `For Each ... Next` + `await foreach` does for you in C# — `GetAsyncEnumerator()` gets the enumerator, `MoveNextAsync()` advances it (and returns `False` when the stream ends), `Current` reads the latest item, and `DisposeAsync()` in a `Finally` block guarantees cleanup (closing the underlying HTTP stream) even if you break out early or an exception is thrown mid-stream.

You'll see this exact shape three times in the codebase: inside `SendMessageStreamAsync`, inside `GroupAiResponseStreamAsync`, and inside `StreamingHelper.ReadChunksAsync` — and you should reuse it anywhere you consume one of these streams yourself.

## How it works internally

Both streaming methods follow the same architecture:

1. The method creates an unbounded `Channel(Of String)` (`System.Threading.Channels`), configured with `SingleWriter = True` / `SingleReader = True` since there's exactly one producer and one consumer.
2. It immediately returns `ch.Reader.ReadAllAsync(cancellationToken)` — an `IAsyncEnumerable(Of String)` backed by the channel's reader. This is what the caller actually iterates.
3. Meanwhile, a background `Task.Run(...)` does the real work:
   - POSTs the request with `Stream = True` and `HttpCompletionOption.ResponseHeadersRead` (so it doesn't wait for the full body before returning).
   - Hands the response to `StreamingHelper.ReadChunksAsync`, which reads raw bytes off the HTTP response stream in 4096-character buffers and yields each non-empty chunk as a `String`.
   - Forwards every chunk into the channel via `ch.Writer.WriteAsync(...)`.
   - On success, calls `ch.Writer.Complete()` so the consumer's loop ends naturally.
   - On failure, calls `ch.Writer.TryComplete(ex)` instead — the exception is rethrown to the consumer the next time they call `MoveNextAsync()`, so a failed stream surfaces as a normal `Try/Catch` around your consuming loop, not a silently empty sequence.
   - A `Finally` block disposes the `HttpResponseMessage` no matter what.

In short: **the channel is the bridge** between "background task pushing HTTP bytes" and "caller pulling text chunks," and it's also what carries exceptions across that boundary.

## Consuming it in your own code

```vb
Private Async Function PrintStreamedReplyAsync(client As KindroidClient, aiId As String, message As String) As Task
    Dim enumerator = client.SendMessageStreamAsync(aiId, message).GetAsyncEnumerator()
    Try
        While Await enumerator.MoveNextAsync()
            Console.Write(enumerator.Current)
        End While
    Catch ex As KindroidException
        Console.WriteLine($"{vbCrLf}Stream failed: {ex.StatusCode} {ex.Message}")
    Finally
        Await enumerator.DisposeAsync()
    End Try
    Console.WriteLine()
End Function
```

A couple of things worth calling out:

- **`Try/Catch` goes around the loop, not just one call.** Since the exception can surface from any `MoveNextAsync()` call partway through the stream, wrap the whole `While` loop.
- **Always dispose the enumerator in `Finally`.** This releases the underlying HTTP stream/response promptly, especially important if you `Exit While` early or an exception is thrown.
- **Cancellation works as normal.** Pass a `CancellationToken` into the streaming method and/or into `GetAsyncEnumerator(cancellationToken)`; cancelling it stops the background read loop and propagates an `OperationCanceledException` to your consumer.

## `Sub Main` and async streaming

If you're calling a streaming method from a console app's `Sub Main`, remember that VB's `Sub Main` can't itself be `Await`-aware in a way the runtime will wait for. The standard pattern is to keep `Sub Main` synchronous and block on an async entry point:

```vb
Sub Main(args As String())
    MainAsync(args).GetAwaiter().GetResult()
End Sub

Private Async Function MainAsync(args As String()) As Task
    ' ... Await client.SendMessageStreamAsync(...) here, using the manual loop above
End Function
```

If `Sub Main` were declared `Async Sub`, it would return as soon as it hit the first `Await`, and the process could exit before any of your streamed output is ever printed.
