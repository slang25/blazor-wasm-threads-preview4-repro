# Blazor WASM threads + .NET 11 preview 4 — `r.mono_wasm_setenv is not a function`

## Description

A vanilla `dotnet new blazorwasm` project targeting `net11.0` with `<WasmEnableThreads>true</WasmEnableThreads>` fails to start at runtime on .NET 11 preview 4. The deputy worker thread throws `TypeError: r.mono_wasm_setenv is not a function`, and Blazor never boots.

The same project builds and runs cleanly with `<WasmEnableThreads>false</WasmEnableThreads>`, and worked on `net10.0` (10.0.x) with threads enabled.

## Versions

- .NET SDK: `11.0.100-preview.4.26230.115`
- `wasm-tools` workload: `11.0.100-preview.4.26230.115`
- `Microsoft.AspNetCore.Components.WebAssembly`: `11.0.0-preview.4.26230.115`
- `Microsoft.AspNetCore.Components.WebAssembly.DevServer`: `11.0.0-preview.4.26230.115`
- OS: macOS (Darwin 25.5.0, arm64)
- Browser: Chrome (latest)

## Repro steps

1. `dotnet new blazorwasm -n WasmThreadsRepro` (template untouched apart from the csproj)
2. Edit `WasmThreadsRepro.csproj`:
   - `<TargetFramework>net11.0</TargetFramework>`
   - Add `<WasmEnableThreads>true</WasmEnableThreads>`
   - Bump both package references to `11.0.0-preview.4.26230.115`
3. `dotnet workload install wasm-tools` (preview 4 manifests)
4. `dotnet run`
5. Open the printed URL in Chrome.

## Expected

The default Blazor WASM "Hello, world!" page renders.

## Actual

Page is blank. Chrome DevTools console shows:

```
MONO_WASM: onRuntimeInitializedAsync() failed Error: mono_wasm_start_deputy_thread_async() failed
TypeError: r.mono_wasm_setenv is not a function
    at .../dotnet.runtime.<hash>.js:3:32103
    at Worker.<anonymous> (.../dotnet.runtime.<hash>.js:3:32336)

worker sent an error! .../dotnet.native.worker.<hash>.mjs:1: Uncaught TypeError: r.mono_wasm_setenv is not a function

Error: Failed to start platform. Reason: Error: mono_wasm_start_deputy_thread_async() failed
TypeError: r.mono_wasm_setenv is not a function
```

The shipped `dotnet.runtime.js` does declare the cwrap (`[!0,"mono_wasm_setenv",null,["string","string"]]`) and calls it as `r.mono_wasm_setenv(e,t)`, but on the deputy worker the binding is `undefined` at call time.

## Workaround

Set `<WasmEnableThreads>false</WasmEnableThreads>`. The page loads with no errors.

## Notes

- Same project on `net10.0` (`Microsoft.AspNetCore.Components.WebAssembly` 10.0.x) with threads enabled works fine.
- Reproduces on `dotnet run`, so a production publish/serve is not required.
