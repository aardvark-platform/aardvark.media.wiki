Aardvark.Media 5.7 introduces substantial internal improvements alongside breaking API changes. This document highlights the most critical updates for consumers.

## Reworked Backends
The Suave and Giraffe backends are now completely independent of each other. Starting with this release, the following packages contain the Media internals and backends:
 * `Aardvark.UI` (now contains backend-independent code from `Aardvark.Service`)
 * `Aardvark.UI.Suave` (renamed from `Aardvark.Service`)
 * `Aardvark.UI.Giraffe` (renamed from `Aardvark.Service.Giraffe`)

`Aardvark.UI.Suave` uses an older Suave version supporting .NET Standard 2.0 and should only be used if you cannot target .NET Core. Otherwise, we highly recommend using the Giraffe backend.

The `Aardvark.UI` package contains the internal Media logic, defining HTTP web parts in a backend-agnostic manner via the `IHttpBackend` interface. If you want to support both Suave and Giraffe (or implement a custom backend), use this interface.

## Server Management
Server management is now uniform and consistent across both backends. The `MutableApp` type implements `IDisposable` and exposes a cancellation token to control the server lifetime:

```fsharp
use mapp = myapp |> App.start

// Find a free port
let port = Server.getFreeTcpPort IPAddress.Loopback

// Start the server. For remote access, use Server.start instead.
// The server automatically shuts down when the mutable app is disposed via its cancellation token.
// Returns a Task that can be used to await server shutdown.
Server.startLocalhost port mapp.CancellationToken [
    MutableApp.toWebPart runtime mapp
    WebPart.ofAssembly someAssembly
    WebPart.ofType<SomeType> // Equivalent to WebPart.ofAssembly typeof<SomeType>.Assembly
] |> ignore

Aardium.run {
    url $"http://localhost:{port}/"
}
```

## Improved Render Control Events
Render control events are now processed immediately on the server, eliminating an unnecessary round trip to the client. This optimization requires events to be defined using dedicated functions.

For after-render events, replace:
```fsharp
onEvent "onRendered" [] Rendered
```
with:
```fsharp
onAfterRender Rendered
```
Similarly, use `onBeforeRender` for before-render events. Legacy event syntax will trigger runtime warnings.

## HTTP Requests
The `Request` type is replaced by the `IHttpRequest` interface:
```fsharp
type IHttpRequest =
    abstract member Path        : string
    abstract member Body        : Stream
    abstract member Method      : string
    abstract member Header      : name: string -> string option
    abstract member Headers     : Map<string, string>
    abstract member QueryParam  : name: string -> string option
    abstract member QueryParams : Map<string, string list>
```
This interface encapsulates more context than the deprecated type (e.g., query parameters with zero or multiple values). Retrieve a single query parameter value using `IHttpRequest.QueryParam`.

## MutableApp Changes
The record-based `MutableApp` type:
```fsharp
MutableApp<'model, 'msg> =
    {
        lock       : obj
        model      : aval<'model>
        ui         : DomNode<'msg>
        update     : Guid -> seq<'msg> -> unit
        updateSync : Guid -> seq<'msg> -> unit
        messages   : IObservable<'msg>
        shutdown   : unit -> unit
    }
```
has been refactored into a class-based type:
```fsharp
[<Class>]
type MutableApp<'model, 'mmodel, 'msg> =
    member UpdateLock        : obj
    member Model             : aval<'model>
    member Dom               : DomNode<'msg>
    member Update            : Guid * seq<'msg> -> unit
    member UpdateSync        : Guid * seq<'msg> -> unit
    member Messages          : IEvent<'msg>
    member MutableModel      : 'mmodel
    member CancellationToken : CancellationToken

    interface IDisposable
    interface IMutableApp<'model, 'msg>
```
Note that the type now accepts three generic parameters. The `shutdown` function has been removed because the class implements `IDisposable`. Use the new `MutableModel` property as a direct replacement for the removed `App.startAndGetState` function.

## CEF Update
The CEF integration now targets [CefSharp](https://github.com/cefsharp/CefSharp/tree/master) with up-to-date CEF binaries. Use `Aardvark.Cef.WinForms` for Windows Forms applications and `Aardvark.Cef.OffScreen` for offscreen rendering. Mapped rendering is implemented via a custom CEF subprocess binary, which can be installed by referencing the `Aardvark.Cef.Process` package.

## Other Notable Changes
* **Renames**:
    * `PathUtils.ofUnixStyle` &rarr; `Path.ofUnixStyle`
    * `ClientValues` &rarr; `RenderClientValues`
    * `ClientInfo` &rarr; `RenderClientInfo`
    * `ClientState` &rarr; `RenderState`
* **Reworked dialogs**: File and folder dialogs have been refactored. Use the primitives from `Aardvark.UI.Primitives.Dialog`.
* **Advanced render commands**: `RenderCommand<'msg>` is now a wrapper around the `RenderCommand` type from `Aardvark.SceneGraph`. This enables complex command sequences beyond basic clear commands. Convert a list of `RenderCommand<'msg>` to an `ISg<'msg>` using `Sg.execute`.
* **Render attributes**: Added the `RenderAttribute` module containing predefined attributes for render controls.
* **Dependencies**: Updated jQuery to version 4.0.0.