# Decisions

Settled decisions and why, current state only. A changed decision is edited in place and its heading carries the date of the latest change; history is in git.

## Repository (2026-11-04)

- Default branch `master`. All repo text is English.
- Research and design drafts are never committed; only distilled, verified conclusions enter `docs/`.
- `AGENTS.md` is the single agent entry point; `CLAUDE.md` is a symlink to it.
- Standalone repository with nothing internal in it: it is meant to become public.

## Rails (2026-11-04)

The project runs on four rails, in order: lightness; a direct, obvious network architecture without invented or unneeded abstractions; minimal allocations; multithreading with no dependency on the Unity loop or main thread (IO, TLS and file writes on native threads, API callable from any thread, core assembly without `UnityEngine`). A change that trades one of them for convenience needs the owner.

## Stack (2026-11-05)

- Own shim in C11, not a fork of 4AVolcano/curl-unity: it exports the curl API, does not pin the NDK and carries an HTTP/3 stack; used only as a reference for curl flags.
- TLS: mbedTLS 4.1 LTS on every platform with a compiled-in Mozilla CA bundle (reasons in `docs/architecture.md` *TLS and trust*).
- Build: CMake + Ninja superbuild, sha256-pinned dependency tarballs in an immutable content-addressed cache; NDK r29, Xcode for Apple, `zig cc` for Linux and Windows (*Windows build*).
- Minimum OS: Android API 25, iOS 15.0, macOS 11.0, Windows 10, Linux glibc 2.17.
- Tests: own minimal C test harness + ctest JUnit; Python fault bench locked by `uv`; privileged network scenarios in a per-run Linux container; Wine in a container for Windows; Unity Test Framework in batchmode; arm64 emulator/simulator on the Mac.
- CI: local gate first, then CI running the same gate.
- Consoles and WebGL stay reachable through the shim's `platform/` layer and, later, a compile-time UnityWebRequest implementation of the same C# types. No backend interface now.

## Bootstrap and toolchain pins (2026-12-29)

- One idempotent `./scripts/bootstrap` sets up a machine or a fresh worktree with no manual steps: `brew bundle` from a checked-in `Brewfile`, the pinned NDK revision via `sdkmanager`, `uv sync` for the bench, the container images (test container by digest, Wine runners built from pinned bases), `dotnet restore`, then a version check against `scripts/versions.env` that fails loudly. Agents run it first; it is safe to rerun.
- Homebrew is not version-checked and Python only against a minimum (`PYTHON_MIN_VERSION`): neither reaches a shipped artifact, the bench's packages are locked in `uv.lock`, and both move under the repository with any `brew upgrade` (auto-update bumps Homebrew; a newer `python@3.x` pulled in as another formula's dependency takes over the unversioned `python3`). Tools that build artifacts stay pinned exactly.
- Xcode is checked, not installed; the pin is 27.3: ASan and TSan work with it on macOS 27 (clean programs exit 0, a heap overflow and a data race are reported). Bootstrap warns below 26.4, where they are broken on macOS 26.

## Native core: ids, events, shutdown (2026-12-29)

Mechanics in `docs/architecture.md` *Threading*, call rules in `docs/abi.md`.
- Events live in per-slot places, not in a shared ring: no event capacity to reserve. Progress is coalesced and rate-limited so that a network chunk does not cost a wakeup.
- No caller-supplied buffers for memory bodies.
- Shutdown detaches curl's resolver threads (`CURLMOPT_QUICK_EXIT`) instead of joining them. Why: `getaddrinfo` cannot be interrupted, so the join stalled the caller, in Unity the main thread, for the whole lookup.
- The ABI version is a field of the client config, not a separate `ugo_abi_version()`; struct layouts are checked in the gate, on the C# side by reflection.
- DNS TTL per client. No `max_host_connections`, no `FSYNC` flag.

## Clock, URL validation, stale client pointer (2026-11-04)

- `ugo_monotonic_us` and event times count system sleep on every platform (`CLOCK_BOOTTIME`, `mach_continuous_time`, `QueryInterruptTime`). Why: one meaning everywhere; a caller deadline that spans a device sleep fires on wake, when the connection is most likely dead. curl's own clock differs per platform and only drives curl's internal timeouts.
- `submit`/`ws_open` parse the URL with curl's URL API and pass the handle via `CURLOPT_CURLU`; a malformed URL or a wrong scheme for the call is `E_INVALID_ARG`. Why: a programmer error must not look like a network failure; one parse per request, no second parse in curl.
- Address reuse of a client pointer freed by `ugo_shutdown_all` is accepted, not guarded by tombstones: in Unity the old domain's code has stopped before the new domain's first `create`, and IL2CPP players have no domain reload.

## Abort (2026-11-05)

- Stopping an operation is "abort" on every surface: `ugo_abort`, `UgoClient.Abort(UgoId)`, `UgoWebSocket.Abort()`. Why: it is the Unity/.NET norm (`UnityWebRequest.Abort`, `ClientWebSocket.Abort`, `HttpWebRequest.Abort`), and one surface should not have two verbs for one action.
- The class is `ABORTED`; its detail names the cause: `CALLER` (`UgoErrorReason.Caller`), `SHUTDOWN`, `BACKGROUND_EXPIRED`.
- `CancellationToken` parameters stay: it is the BCL type callers already hold. A triggered token aborts the operation, as `Abort` does.

## Methods, request bodies, implicit headers (2026-11-04)

- Any RFC 9110 method token, standard or custom; the public type is `System.Net.Http.HttpMethod`. The ABI carries the method as a validated token (≤ 32 `tchar`s, case-sensitive, no normalisation, unlike HttpClient). The curl mode follows the body, not the method; `CUSTOMREQUEST` names the method. The body is independent of the method.
- HEAD sends and reads no body; HEAD with a body is `E_INVALID_ARG`. CONNECT is rejected as invalid input: no tunnel lifecycle.
- `UGO_BODY_NONE` means no body at all; the managed layer turns an unset body into an empty one for every method except GET, HEAD, DELETE and OPTIONS, so POST, PUT, PATCH, TRACE and custom methods send `Content-Length: 0` as HttpClient does.
- Implicit-header suppression appends curl's `Name:` removal lines only for names the caller did not send, and never `Content-Type:` for multipart (curl derives the boundary header from it).
- Request bodies are sent exactly as given and never compressed (contract *Request body*): a caller may sign the wire bytes.

## Response bodies, caps, timeouts (2026-11-04)

- Non-2xx bodies are delivered for memory responses. A non-2xx response to a file download writes no file; its body is kept in memory up to `UGO_ERROR_BODY_MAX` (64 KiB: enough for JSON or HTML error pages, small against the default 16 MiB memory cap). An empty 2xx file response creates or truncates the file in `finish`.
- A body over its memory cap aborts the transfer instead of draining and dropping the rest: a misbehaving server cannot make the client read an unbounded error page. The result keeps exactly the cap bytes. A non-2xx response stays `HTTP_STATUS` (detail `MEMORY_LIMIT`), for memory sinks too, so status-based retry policy sees the status; a 2xx is `TRANSFER`.
- The file sink deletes its partial file on abort or failure before `completed`, unless the request asks to keep it or to resume: the same behaviour as UnityWebRequest's `removeFileOnAbort`, and callers never race the native writer.
- Low-speed abort is per request, both values or neither, seconds in the ABI (curl's granularity). The managed API names it by its main use: `StallTimeout` is how long the speed may stay below the threshold, rounded up to whole seconds like the other durations, and alone means 1 byte per second, the lowest threshold curl takes. The speed is curl's average over its last 5 seconds (`CURL_SPEED_RECORDS`, `lib/progress.c` at `curl-8_23_0`), so silence after an active transfer is noticed about 5 s later than the timeout; `MinimumSpeedBytesPerSecond` is an optional higher threshold and is rejected without it. Why: a threshold and a window that must be set together hid the one knob that ends a request the server never answers. It stays off by default: any value breaks long polling.

## Resume of an interrupted download (2026-11-05)

Mechanics in `docs/abi.md` *Transfer lifecycle* and `docs/architecture.md` *Bodies*; why not `CURLOPT_RESUME_FROM_LARGE`: architecture.md *Verified upstream facts*.
- Opt-in, and the file is the only state: naming, validation and commit are the caller's, and a validator sidecar would have to be kept consistent with them. No offset field either: truncating the file to a verified prefix resumes from there.
- No validator is required: content-addressed URLs need none. Otherwise the caller sends `If-Range` with a strong `ETag` or, only when there was no `ETag`, a strong `Last-Modified` date (RFC 9110 §13.1.5).
- A `416` that reports the file's length means complete, as in the curl CLI's `-C -`. A short `206` (chunking CDNs) is treated as a cut connection, so each retry advances. `RESUME_MISMATCH` is a detail, not a class: the host is not to blame.
- The file is deleted only when the server contradicts it, so that an ordinary retry starts from zero instead of failing the same way; a merely malformed answer says nothing against the bytes on disk. `KEEP_PARTIAL` always wins: the caller may continue from another origin.
- Never decoded: ranges count encoded bytes. Progress is whole-file to spare the caller the arithmetic; its total comes from the checked `Content-Range`, since offset + `Content-Length` can overflow.

## Response compression (2026-11-05)

Mechanics in `docs/abi.md` *Transfer lifecycle* (*Content coding*) and `docs/architecture.md` *Bodies*.
- zlib is built from source and linked statically: the system copies (NDK, iOS) vary in version. The tarball comes from the GitHub release, since zlib.net keeps only the current version. Cost: 16–33 KB per target.
- No brotli or zstd: every CDN and API server can serve gzip, and each codec costs size. Only `gzip` is advertised: `deflate` is no smaller, and servers disagree on whether it is zlib-wrapped or raw. curl decodes both if sent unasked.
- A caller `Accept-Encoding` is the opt-out: whoever asks for an encoding wants the encoded bytes (signed body, pass-through cache).
- Memory caps count decoded bytes, so a gzip bomb stops at the cap. The file sink has no such bound: hosts are trusted (owner's call). Byte counters stay on the wire's encoded bytes, consistent with `Content-Length`.
- A decoding failure has no detail of its own: retry policy is that of a cut connection. Why a bare `CURLE_WRITE_ERROR` is the decoder's: abi.md, item 21. Early end of stream: *curl patch: unfinished content coding*.

## curl patch: unfinished content coding (2026-11-05)

- Patched rather than waiting for upstream: a truncated body would pass as complete, and the shim cannot detect it, because zlib's state and the encoded bytes stay inside curl. Defect, tests and drop condition: patches.md *curl-8.23.0-unfinished-content-encoding.patch*.

## Redirects (2026-11-06)

Hop rules, credentials, timing and connection cost in `docs/abi.md` *Transfer lifecycle* and *WebSocket lifecycle*; curl facts at `curl-8_23_0`.
- **HTTP** redirects stay in curl, which owns body replay and rewinds.
- **303** becomes GET because replaying a non-idempotent request can repeat its side effect (RFC 9110 §15.4.4). The shim re-issues it: curl's `CURLFOLLOW_OBEYCODE` switches the method but keeps caller-set headers (`lib/http.c`), and a kept `Content-Length` makes the server wait for a body that never comes.
- **Hook for the 303:** `CURLOPT_PREREQFUNCTION` is the only one between curl following the 303 and sending the next request. By then curl has read the 303 to its end, resolved `Location`, checked the scheme and counted the hop, so those failures stay curl's. Failing in the header callback would abandon the 303's body mid-read.
- **WebSocket handshakes** follow redirects so that callers need no redirect loop. The shim does it: curl fails any final response to an upgrade in `http_on_response` (`lib/http.c`) before `multistate_performing` (`lib/multi.c`) reaches its follow branch, so `CURLOPT_FOLLOWLOCATION` never acts on `ws`/`wss`.
- **Credentials on both re-issues** are filtered by the shim against the original origin: to curl a re-issue is a new transfer whose initial origin is the redirect target, so curl itself would send `Authorization` (`Curl_auth_allowed_to_host`, `lib/vauth/vauth.c`) and a custom `Host` (`lib/http.c`, `lib/transfer.c`) there.

## Contract scope for a public library (2026-11-06)

- **Decision:** the contract describes a public library. What the base specifications require of a client (RFC 9110/9112/9113, RFC 6455) is in, implemented or listed in debt.md; optional features and extensions are in only where the contract names them. Under it: WebSocket binary messages (an RFC 6455 data frame type, expected of any client) and GET after 303 (*Redirects*).
- **Kept out:** permessage-deflate (RFC 7692 extension). curl 8.23 has no support and rejects RSV1 frames, so it needs a curl patch or our own framing in `CURLWS_RAW_MODE`, plus a zlib inflate and deflate context per socket (hundreds of KB each with the default window), against rail 1; many servers leave it off for that memory, and applications can compress payloads in binary messages. Proxies stay out (`PROXY` in the disabled-feature list, `native/deps/CMakeLists.txt`), the OS trust store too (architecture.md *TLS and trust*).
- **Stated:** the connection bound counts TCP connections, not HTTP/2 streams, and a transfer queued natively for a free connection spends its connect and total timeouts while waiting (`lib/url.c`, `lib/multi.c` at `curl-8_23_0`).

## Fire-and-forget and iOS finish in background (2026-11-05)

- `detached` and iOS `finish_in_background` are separate flags, usable together or alone (abi.md *Transfer lifecycle*). Mechanism, locking and expiry: `docs/architecture.md` *Finish in background (iOS)*.
- `platform/ios.m` is Objective-C with ARC: the expiration block and the slot share the task object without manual lifetime code.

## WebSocket protocol handling (2026-11-06)

Control frames, handshake check, buffers and back-pressure: `docs/architecture.md` *WebSocket*.
- **A protocol error ends the socket once our CLOSE is written**, without reading further or waiting for the server's CLOSE. Why: RFC 6455 §7.1.7 fails the connection at once; a server that keeps sending would otherwise hold the socket until the close timeout, with every further frame parsed for nothing. Errors found by curl's decoder: debt.md *Framing errors close without CLOSE*.

## WebSocket API (2026-11-06)

Signatures and lifetimes: XML comments of `UgoWebSocket.cs`. Wire semantics: `docs/abi.md` *WebSocket lifecycle*; the single send export: abi.md, item 22.
- The listener is fixed at open, so no event can precede the subscription. One listener class replaces three delegates and their closures. Failure folds into `OnClosed` because every socket ends with one `completed`.
- Without a listener, one internal source object per socket backs the open and receive `ValueTask`s, which keeps `IValueTaskSource` off the public type. One receive at a time, as in `ClientWebSocket`; names follow `System.Net.WebSockets` too.
- A message is a view of the native backlog: unreleased messages are the back-pressure, and nothing is copied. Access after release throws, by one volatile read of the highest released sequence, instead of reading recycled memory.
- `Send` takes a span, not `ReadOnlyMemory`, because the bytes are copied before return: `stackalloc` and pooled memory work. The type argument is mandatory for a span, so bytes never silently go out as text. A full buffer is normal flow for a game loop, hence a status and not an exception.
- UTF-8 is validated natively before the lock. `E_INVALID_ARG` covers both bad text and an oversized message; the managed layer tells them apart by the send-buffer size it keeps.
- No `CancellationToken`: `Abort` and `Dispose` cover it without a registration per socket.
- `UgoHeadersEvent` is the one shape for handshake headers (`OnOpen`, `TryGetHandshake`, result). The awaitable form needs them at open, for the negotiated subprotocol or a session header.
- No `Closing` state: a server or protocol close cannot be seen before `completed`, so it would be wrong half the time. `Send`'s status answers "can I send".

## Public C# API shape (2026-11-05)

- Code name `UgoHttp` (namespace, assemblies, types) per .NET naming guidelines; the repo, brand and package display name stay `UgoHTTP`. Public types keep the `Ugo` prefix: no clash with `System.Net.Http` or callers' own `HttpRequest`.
- Dual, as in .NET: every operation has an awaitable form and a callback form over the same core.
- Drain: chosen per client at creation. Default background mode: one library-owned drain thread per client (started lazily, stopped by shutdown) completes awaitables and runs callbacks; the caller moves to its own thread if it needs one. Manual mode: the caller drains on a thread it picks, as rail 4 states; awaitables and callbacks complete inside that drain call. Raw draining is unavailable in background mode. Why: an awaitable must complete in the Editor and plain .NET with nothing pumping.
- An aborted request completes like any other in both forms: a response with an `Aborted` error, or the real result when the abort came too late. No `OperationCanceledException`.
- Request headers: an ordered name/value list, duplicates allowed, CR, LF and NUL rejected; no curl header syntax in the public API.
- The ABI mirror types (`ugo_*` structs, constants) are internal; the public surface is typed managed views.
- Public input buffers are `ReadOnlyMemory<T>` (bytes, form parts, header lists, CA bundle): the netstandard2.1 idiom, and pooled or native-backed memory works without a copy. WebSocket send takes a span (*WebSocket API*).
- An exception escaping a user callback or event handler is rethrown on the thread pool (async-void semantics) in both drain modes; draining continues. Plain .NET treats it as unhandled.
- `EnqueueDetached` has only the synchronous form: its result is acceptance, known on return.
- The operation bound is named `OperationSlots`, not `MaxOperations`: it is the size of the preallocated slot table, counts finished operations not yet disposed, and a caller reading it as a concurrency limit sets it too low. 0 means `DefaultOperationSlots` (64), so `new UgoClient()` works: about 1 KiB of native memory per slot, and 64 is the size the per-client memory figures were measured at (debt.md). A submit past it still fails with `NoCapacity`; no queue (contract.md *Concurrency*).

## Completion sources under Unity's corlib (2026-11-05)

- Every reused `ManualResetValueTaskSourceCore` in the package (`UgoOperation` per HTTP slot, the socket's open and receive sources) reports `Pending` from `GetStatus` while the draining thread's `SetResult` still touches the core: until it returns, or until it hands over to the registered continuation. Continuations are registered on the core as a fixed callback cached per source; it drops the flag under the same lock, then calls the caller's continuation outside the lock, so a continuation run inline by `SetResult` sees its operation complete. Execution and synchronization context handling stays the core's: the fixed callback is registered with the caller's flags. Why: Unity's corlib (Mono and IL2CPP, 6000.0 and 6000.3) marks the core complete before `SetResult` publishes its continuation slot, and its `GetStatus` checks only the mark; .NET's also requires the slot published, which closes the polling window without waiting for `SetResult` to return. A caller that polls `IsCompleted` or calls `AsTask()` in that window takes the result, the source resets, the caller starts the next wait, and the unfinished `SetResult` then invokes or poisons that wait's continuation: `InvalidOperationException` from `GetResult`, a stale result, or a continuation run twice.
- Not reproducible on .NET (`tests/dotnet`): its corlib already has the check. The regression test is `StressTests.PolledResultFollowedAtOnceByTheNextWait` in Unity EditMode (2 s after every worker is connected, at least 200 pairs per worker); without the flag a console run of the same loop on Unity's Mono fails within 2 s every time. `ContinuationSeesItsOperationCompleted` (dotnet and EditMode) and `ReceiveContinuationSeesItsMessage` check that a continuation sees its operation complete.

## CA bundle parsed once per client (2026-11-05)

Mechanics and curl facts in `docs/architecture.md` *TLS and trust* and *Verified upstream facts*.
- One parse per client instead of curl's per connection saves about 2 ms per fresh connection.
- Parsed at the first TLS connection, on the owner thread, not in `ugo_client_create`: that call may come from the Unity main thread, and a client that never opens TLS pays nothing.
- A partly parsed bundle is refused whole: a silently missing root only shows up later as a verification failure on some host.
- Only success is cached: a skipped certificate can hide a transient allocation failure, and caching the rejection would break TLS for the client's lifetime.
- The native test expects curl 60 (untrusted) against the bench with the built-in bundle, not 58: that proves the bundle parses fully.
- With `UGO_CLIENT_TLS_INSECURE_DEV` the callback is not set and no chain is loaded.

## mbedTLS configuration (2026-11-06)

In `native/deps/client_config.h`:
- `MBEDTLS_DEBUG_C` is undefined. Why: curl calls into it only when built with `MBEDTLS_DEBUG`, yet the record path still paid for it (1.2% of owner-thread CPU on a 5×20 MiB HTTPS download, Pixel 7a), and `libugo.so` shrinks by 60 KB on android-arm64.
- `MBEDTLS_PSA_ASSUME_EXCLUSIVE_BUFFERS` is defined: otherwise PSA allocates and copies buffers per TLS record and per WebSocket mask, contradicting architecture.md *Allocations*. All buffers passed to PSA are private to the process; no untrusted process can modify them during a crypto operation. The built-in GCM and ChaCha20 drivers allow exact in-place input/output (`input == output`), and mbedTLS CI exercises this configuration.
- `MBEDTLS_CIPHER_C` is disabled by removing PSA unauthenticated cipher modes, CMAC, its PBKDF2 variant and NIST key wrapping; AES-GCM uses the one-block cipher layer (`MBEDTLS_BLOCK_CIPHER_C`), which calls AES directly; the four-block GCM patch below is compiled only with this layer. Why: 17–38 KB less per library (android-arm64 1,208,248 → 1,169,824 B without the patch) and about 7–13% faster on 1 KiB records on a Xiaomi 24129PN74G and a Pixel 7a; on 16 KiB records the layer alone changed nothing on the Xiaomi and 3–5% on the Pixel. Cost: TLS 1.2 CBC suites and the removed PSA algorithms are unavailable; TLS 1.2 AEAD suites and TLS 1.3 remain.
- `MBEDTLS_AESCE_C` is off for Windows ARM64 (*Windows build*).
- AArch64 AES-GCM runs four blocks at a time, through a patch to the pinned mbedTLS (patches.md *mbedtls-4.1.1-aesce-gcm-4block.patch*). Why a patch rather than waiting: the stock loop waits on one AESE chain per block, so a phone core stays near 1 GiB/s whatever layer dispatches AES; one-shot 16 KiB record decryption went 1041 → 4864 MiB/s (AES-128) and 1041 → 4045 MiB/s (AES-256) on a Xiaomi 24129PN74G, 894 → 3451 and 690 → 2909 on a Pixel 7a, 1 KiB records 2.2–2.7×. Upstream's multi-block path (TF-PSA-Crypto PR #702) is unmerged.

## Editor and Play Mode lifetime (2026-11-05)

Boundaries in `docs/contract.md` *Editor*, mechanics in `docs/architecture.md` *Unity glue and Editor*.
- The sweep runs on `EnteredEditMode`, not earlier, so that requests from the game's `OnDestroy` are still accepted. It disposes only clients created since Play Mode was entered, so edit-time tools keep theirs, and leaves the domain open for new ones.
- A snapshot of the existing registry, under the lock client constructors take, covers clients created on any thread with no flag, constructor tagging or second registry.

## Glue assembly survives stripping (2026-11-04)

- `UgoHttp.Unity` is marked `[assembly: UnityEngine.Scripting.AlwaysLinkAssembly]`. Why: no game code references the glue, so UnityLinker never processes it and removes the whole assembly, `[RuntimeInitializeOnLoadMethod]` included. With the attribute, UnityLinker (High) keeps `Lifetime.Install` and `UgoClient.ShutdownForDomainUnload`. `[Preserve]` inside the glue would not help: the linker never opens an unreferenced assembly; the attribute is the documented switch for exactly that and needs no extra asset, unlike `link.xml`.
- The ABI mirror types need no rooting. UnityLinker (High) run on a root that uses `UgoClient` and never calls `UgoAbi.Dump()` keeps every field of every mirror struct it keeps, unused `reserved` fields included (sequential layout), and drops only whole unused structs. A struct the code passes or reads is therefore never shortened.

## Editor tracker (2026-11-05)

Mechanics in `docs/architecture.md` *Tracker*.
- **Why a tracker:** a response, socket or message the caller forgets to dispose pins a slot until the client refuses new work (`NoCapacity`), and response structs have no finalizer to report it. It reads the existing slot table: a separate registry would duplicate the lifecycle.
- **Why always on in the Editor:** objects created before tracking was turned on would show no URL. The metadata is cheap next to a transfer; the stack walk is not, so it is opt-in.
- **Why a ring:** a short request can start and end between two refreshes, so history is recorded at release. Ordinary rows expire so that they do not bury live ones.
- **What counts as a leak:** only `Reclaimed at Play Mode exit`, kept until evicted because the sweep erases the other evidence. `Closed with client` is neutral: disposal can deliver a response before its await continuation runs, or come from a callback, so a slot still held then proves nothing.
- **Players: a runtime switch only the Editor sets, not compile-out**, so that the shipped core is the one the .NET tests check, allocation tests included.

## Apple artifacts (2026-11-05)

Build mechanics are in `docs/architecture.md` *Build*.
- **macOS:** one universal `Plugins/macOS/ugo.bundle`, Editor + standalone, as the contract states. Why a bundle and not a universal dylib: it is the loadable-plugin form Unity documents for macOS, carries an `Info.plist` that signing and notarization of a standalone build expect, and is what established native Unity plugins ship. Ad-hoc signature because arm64 macOS refuses unsigned code; a game re-signs it with its identity. The per-arch `libugo.dylib` is never staged: two plugins named `ugo` in one Editor collide.
- **iOS:** `Plugins/iOS/libugo.xcframework`, static, `__Internal`, each archive one prelinked relocatable object with only `ugo_*` global. Why: an app that also links another SDK's curl, mbedTLS or nghttp2 must not clash (`verify` links such an app). `-fno-common` because two tentative definitions survived the prelink as private-extern commons under linker-generated names (`l3695`) that a second prelinked SDK could share and silently merge.
- **Size budget on iOS** is the growth of a dead-stripped app that references every export, not the archive: the archive carries relocations and code the app link drops.
- **`CMAKE_OSX_*` as cache entries:** without them the x86_64 slices silently built for the host architecture (dependencies set CMP0126 OLD).
- **Older consumer Xcode:** Apple static libraries must link with a consumer Xcode older than the build Xcode. A weak import of an availability-gated API still requires that symbol in the consumer's linking SDK: curl's iOS 27 `pipe2` path breaks an archive link with Xcode 26.2 even though the deployment target is older. curl is built with `HAVE_BUILTIN_AVAILABLE=OFF` on every Apple target, so its wakeup pipe uses `pipe` and `fcntl(FD_CLOEXEC)` instead of `pipe2`; the cost is two extra `fcntl` calls per client wakeup pipe, not per request or wakeup. `verify` rejects any weak undefined symbol in each iOS static slice and each macOS dylib and bundle slice, naming the symbols.

## Android and Linux artifacts (2026-11-05)

- **Android:** arm64-v8a, armeabi-v7a and x86_64.
- **Linux:** x86_64 and arm64 both ship; arm64 also feeds the container tests. The x86_64 smoke runs in docker under `linux/amd64` emulation on a separately pinned per-platform manifest digest: the classic image store keeps one platform per reference, so the arm64 and amd64 smokes must not share one.
- **Linux ARM64 importer:** Standalone Linux64 ARM64 only, Editor off. Unity 6000.3 has neither: its Editor importer refuses ARM64 for a Linux Editor (`CanSelectArch`), and `OSArchitecture.ARM64` is documented as "Supported for MacOS and Windows", so no Linux player or dedicated server builds for ARM64 yet. The binary still ships because the importer setting exists: a headless host loading the plugin by path, or a later Unity that adds the player, needs no new release.
- **Folders and importer values** (Windows and Linux): the importer value comes from Unity 6000.3's own importer (`DesktopPluginImporterExtension`, `EditorPluginImporterExtension` in `UnityEditor.CoreModule.dll`): Standalone Win64 and Linux64 accept CPU `x86_64` and `ARM64`, and the CPU in the `.meta` decides which build gets the plugin (a player build copies it into its own `ARM64/` directory). The package folder name carries no meaning to Unity: `Plugins/Windows/arm64` and `Plugins/Linux/arm64`, lowercase like their `x86_64` and `arm64-v8a` siblings (owner's call). Fixed GUIDs in `native/unity/Plugins/`.

## No build host paths in artifacts (2026-11-20)

- Dependencies build with `-ffile-prefix-map=<checkout>=.`, and `./scripts/verify` fails if a shipped artifact contains the checkout path or the home directory. Why: nghttp2 strips `NDEBUG` from its flags on purpose (assertions stay on in release), so `__FILE__` put the absolute build path into the Android libraries; Apple's and zig's `assert` use the bare file name. Also makes the artifacts independent of where the checkout lives.

## Windows build (2026-11-05)

Mechanics in `docs/architecture.md` *Build*.
- `ugo.dll` for x64 and ARM64 is built on the Mac with `zig cc -target x86_64-windows-gnu` / `aarch64-windows-gnu` (pinned `ZIG_VERSION`, the Linux toolchain). Why the mingw ABI is acceptable: the C ABI is plain C with blittable structs, nothing allocated on one side is freed on the other, and no C++ or CRT object crosses it, so the mingw/MSVC differences (C++ mangling and exceptions, `long double`, separate CRT heaps) never reach P/Invoke. ARM64 is plain ARM64, not ARM64EC: Unity's Windows ARM64 Editor and player are native ARM64 processes.
- C runtime: the mingw CRT objects are linked in and the CRT itself is the system UCRT through `api-ms-win-crt-*` API sets (zig's mingw default). Why: UCRT ships with Windows 10+, which Unity 6 requires; no mingw DLL to ship or to collide with another plugin's copy in the Editor; `msvcrt.dll` is legacy. `verify` fails on any import outside the pinned set and checks the PE machine of each DLL.
- `QueryInterruptTime` is imported from `api-ms-win-core-realtime-l1-1-1.dll`, where Windows 10 exports it (mingw's `kernel32` import library lacks it). Kept over `QueryUnbiasedInterruptTime`, which stops during sleep and would break the clock `docs/abi.md` promises.
- mbedTLS threading on Windows is `MBEDTLS_THREADING_ALT` over SRW locks and condition variables, installed by `plat_tls_init()` first in `process_init` (`platform/windows_tls.c`; a no-op in `posix.c`, other platforms keep `MBEDTLS_THREADING_PTHREAD`). Why: mbedTLS 4.1 offers only pthread or ALT, and its `mbedtls_threading_set_alt` must run before any mbedTLS call, `psa_crypto_init` inside `curl_global_init` included; winpthreads (zig carries its source) would be another emulation layer over the same primitives `platform/windows.c` already uses. `mbedtls_threading_free_alt` is never called: SRW locks own no resources, so nothing leaks when the DLL or the process goes away. The glue is a separate file because `ugo-smoke.exe` links it without the rest of the shim.
- `native/deps/threading_alt.h` declares pointer-sized stand-ins, checked against `SRWLOCK`/`CONDITION_VARIABLE` with `_Static_assert`: mbedTLS includes it from every unit that sees `mbedtls/threading.h`, curl's included, and `windows.h` there would spread its macros.
- **No AES/PMULL instructions on ARM64:** `MBEDTLS_AESCE_C` is off for `_WIN32` + aarch64, so AES and GCM's GHASH run in mbedTLS's portable C. Why: mbedTLS detects the Armv8 crypto extensions at runtime only on Linux and assumes them elsewhere (`MBEDTLS_AESCE_HAS_SUPPORT()` is 1 in `aesce.h`), while Microsoft's ARM64 ABI makes them optional (`PF_ARM_V8_CRYPTO_INSTRUCTIONS_AVAILABLE`): the DLL held 64 such instructions and would fault on a CPU without them. A Windows check inside mbedTLS's AESCE code would be a patch to a pinned dependency. Cost: software AES and GHASH, several times slower per byte than the instructions (not measured; bulk TLS throughput only, handshakes are dominated by public-key work), and 2560 bytes of DLL. `verify windows-arm64` disassembles the DLL and fails on `aese`, `aesd`, `aesmc`, `aesimc`, `pmull`, `pmull2`. Linux and Android arm64 keep AESCE behind mbedTLS's `getauxval` check; Apple arm64 always has the extensions.
- Importers: x64 for the Editor (Windows, x86_64) and Standalone Win64; ARM64 for the Editor (Windows, ARM64) and Standalone Win64 ARM64. No PDB: zig can emit one with `-g`, not wired (debt.md *Windows symbols*).
- **Runtime check without Windows:** `verify` runs the probes under Wine 10 in containers (testing.md *Tooling*, inputs in architecture.md *Build*). Debian trixie, because bookworm's Wine 8.0 aborts on `QueryInterruptTime`. Built from hash-pinned Debian-signed packages, not a third-party image.
- Debian's arm64 `ntdll.so` is marked BTI, but its syscall dispatchers have no landing pads: on a CPU with BTI (Apple M4) every syscall from PE code raises `SIGILL` and `wineboot` spins. `tests/wine/Dockerfile` clears that bit and fails the build if the note is not found.

## Windows build host (2026-11-07)

- A Windows x64 machine (Git Bash) is a second build host for the Linux, Android and Windows targets and for the console ports that need a Windows-only SDK. The Mac stays the only host for Apple targets, `package` and releases.
- Tools come from sha256-pinned upstream archives (curl among them: the bench selftest needs HTTP/2) extracted once into `~/.cache/ugohttp/tools/<sha256>/`, not winget: exact versions, no administrator rights, nothing global. Python is the pinned python-build-standalone build; `scripts/python` runs it, every wrapper goes through it. Docker Desktop and the .NET SDK are system installs, checked, not installed; Docker has its own Windows pin, .NET shares `DOTNET_VERSION`.
- The gate on Windows runs its own steps: no `package` (it needs the Apple artifacts), no host `native-asan`/`native-tsan` (zig has no sanitizers for `windows-gnu`; the container steps cover them), no `android-player`/`ios-player` yet. `unity-editmode` uses `ugo.dll` there.
- The fault container runs the host's architecture, each with its own package lock: emulated containers would make sanitizer and `tc` results untrustworthy. `packages-amd64.lock` is apt's resolution of the same package list in the pinned amd64 base, hashes from Debian's `Packages` indexes.
- `windows-x64` probes run natively on a Windows host instead of Wine. Windows has no SIGTERM: there the bench stops when the named event `ugohttp-bench-stop-<pid>` is set (pid from its ready line, since the venv's `python.exe` is a launcher), which outlives a Unity domain reload as a pipe would not.

## Ports outside the repository (2026-11-07)

- A platform whose SDK is under NDA (Nintendo Switch first) is a separate private repository and package that builds this repository's sources with its own toolchain and platform layer. This repository carries only what such a port needs generically: the `UGO_PLATFORM_CONFIG_FILE` hook in `native/deps/client_config.*` (architecture.md *Portability*), `__Internal` for `UNITY_SWITCH` in `NativeMethods.cs` (Unity links Switch plugins statically, as on iOS), and fixes to shared code such as `curl-8.23.0-wakeup-nodelay.patch`.

## Size and performance against UnityWebRequest (2026-11-06)

- **Size budget:** `libugo` ≤ 1.25 MiB (`LIBUGO_MAX_BYTES` in `scripts/versions.env`) per ABI, checked by `./scripts/verify`. Raise it only with a reason in this file. APK deltas are compared over an empty player: Unity strips `libunity.so` per used module on Android, so UnityWebRequest is not free.
- **Pass criteria of the benchmark:** testing.md *Benchmark against other clients*; results in README *Benchmarks*.
- **No RSS parity:** the contract does not promise it, because the result depends on the workload. UgoHTTP's library loads on first use while UnityWebRequest is already resident, yet UgoHTTP can retain less after downloads. What could be cut: debt.md *The first client costs about 1 MiB RSS, mostly library code*.

## No PIPEWAIT (2026-11-04)

- `CURLOPT_PIPEWAIT` stays off: parallel requests started before the first connection to a host has negotiated its protocol each open their own connection (about 93 KiB PSS per extra connection on Pixel 7a); later requests multiplex over HTTP/2.
- Why: in curl 8.23.0 a transfer waiting on PIPEWAIT is not woken when the connection settles on HTTP/1.1 (ALPN h1 or cleartext), so parallel HTTP/1.1 requests serialise behind the first. No local curl patch; `https1_parallel_not_queued` in `native/tests/test_ugo.c` guards it.

## Unity package delivery and releases (2026-11-05)

- Consumers add the package to `Packages/manifest.json` by git URL with `?path=package#vX.Y.Z`; versions are git tags and branches. OpenUPM, when the repo goes public, tracks the same tags.
- `master` holds sources only: `package/` with committed `.meta` files (fixed GUIDs, required because a git-installed package is immutable and Unity ignores assets without metas), native binaries never committed there (`package/Plugins/` ignored).
- The `upm` branch mirrors the repo layout: the package sits in `package/` with every shipped plugin and its import-settings `.meta`; each release is a tag on that branch. Why: one artifact for every consumer, binaries out of `master` history, no Git LFS requirement on consumers; one install path shape for every ref, the same subpath as `master` (owner's call).
- `./scripts/package <dir>` writes that tree: tracked `package/` files and every shipped plugin with its `.meta` from `native/unity/`, refusing a non-empty directory and any missing artifact; the same `out/` gives the same tree (`tree_sha256`).
- Until a CI release job exists, releases are cut locally with `./scripts/release X.Y.Z` after a full green gate on the clean release commit; it assembles `upm` and creates its annotated tag, leaving pushes to the operator. The target is CI building every target, running the gate and committing `upm` the same way.

## Plugin staging and player tests (2026-11-05)

- Importer `.meta` templates with fixed GUIDs live in `native/unity/`: `./scripts/build` and `./scripts/package` stage the same ones.
- The IL2CPP player test is a plain app reporting JSON, not Unity Test Framework's player connection, which runs over the adb server shared by all agents' devices on a machine and installs every player under one package id. Details in `docs/testing.md` *Tooling*.
- `tests/player/` is in the repo so that a remote Mac or any worktree can run the player steps from a plain checkout.
- The benchmark against UnityWebRequest and other clients stays outside the repo: it depends on commercial packages that a public repository cannot carry.
