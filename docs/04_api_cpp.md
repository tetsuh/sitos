# sitos — C++ API Specification

namespace: `sitos::`. C++20. The header is `#include <sitos/sitos.hpp>` (umbrella).
Exceptions are used only for unrecoverable errors in constructors/factories. All other errors are represented by return values.

## 1. Basic Types

```cpp
namespace sitos {

/// Value type. Corresponds to the five payload v1 types ([03_wire_protocol.md] §2.1)
class ParamValue {
public:
    using Variant = std::variant<bool, std::int64_t, double,
                                 std::string, std::vector<std::byte>>;

    // Construction (numeric types are normalized to S64/DP: int32→S64, float→DP, etc.)
    template<typename T> explicit ParamValue(T&& v);

    ValueType type() const;   // enum class ValueType { Bool, S64, Dp, Str, Bytes }

    /// Typed extraction. Arithmetic casts are allowed among numeric types (Bool/S64/Dp).
    /// Impossible combinations return std::nullopt.
    template<typename T> std::optional<T> As() const;

    /// View a Bytes value as an array of T (zero-copy). T is trivially copyable.
    /// Returns std::nullopt if the value is not Bytes or its size is not a multiple of sizeof(T).
    template<typename T> std::optional<std::span<const T>> AsSpan() const;

    /// Encode/decode to/from payload v1
    std::vector<std::byte> Encode() const;
    static std::optional<ParamValue> Decode(std::span<const std::byte> payload);
};

/// Result with an exclusive value or ErrorInfo state. See include/sitos/result.hpp.
template<typename T>
class Result {
public:
    static Result Ok(T value);
    static Result Err(std::error_code cause);
    static Result Err(Status status, std::string message = {},
                      std::error_code cause = {});
    template<typename U> static Result ErrFrom(const Result<U>& source);
    bool IsOk() const noexcept;
    Status StatusCode() const noexcept;
    std::string_view Message() const noexcept;
    const T& Value() const &;  // Requires IsOk().
    T& Value() &;              // Requires IsOk().
    T&& Value() &&;            // Requires IsOk().
    const std::error_code& Error() const;  // Requires !IsOk().
};

/// Result<void> has the same status/error observers without a value.
template<> class Result<void>;

// Message() borrows the diagnostic string. Its view remains valid only while
// the Result and its error state live, and assignment or move invalidates it.

/// Public error state containing stable classification, diagnostics, and native cause.
struct ErrorInfo {
    Status status;
    std::string message;
    std::error_code cause;
};

// Numeric values are stable because MakeErrorCode publishes them.
enum class Status {
    Ok = 0,
    NotFound = 1,
    TypeMismatch = 2,
    Timeout = 3,
    Disconnected = 4,
    ReadOnly = 5,
    InvalidKey = 6,
    InvalidArgument = 7,
    Error = 8,
    OutcomeUnknown = 9,  // observed by StorageNode, no stronger application claim (ADR-0028)
    StateLost = 10,      // the Session's volatile parameter state was released or lost (ADR-0036)
    CatalogUnavailable = 11  // the durable session catalog is unavailable (ADR-0036)
};
const std::error_category& StatusErrorCategory() noexcept;
std::error_code MakeErrorCode(Status status);

/// Shared client configuration. Empty JSON is invalid; nullopt selects Zenoh defaults.
struct ClientConfig {
    std::string prefix = "sitos";
    std::optional<std::string> zenoh_config_json;
    std::chrono::milliseconds query_timeout{5000};
    std::shared_ptr<LogSink> log_sink = DefaultLogSink();
};
Result<void> ValidateClientConfig(const ClientConfig& config);

/// Payload format identifier ([03] §2.2). Corresponds to transport Encoding.
struct Encoding {
    static constexpr std::string_view kSitosV1 = "sitos.v1";
    static constexpr std::string_view kSitosV1Batch = "sitos.v1.batch";
    static constexpr std::string_view kSitosV1Ack = "sitos.v1.ack";
    std::string id;
};

/// Common sink for List APIs. Returning false aborts enumeration.
using ListSink = std::function<bool(std::string_view key, const ParamValue&)>;

/// RAII handle for subscriptions/queryables. Destruction undeclares it.
class Subscription;
class Queryable;

/// RAII handle for a liveliness token (ADR-0037). Destruction withdraws it.
class LivelinessToken;

} // namespace sitos
```

Key arguments are `std::string_view` in all APIs. Invalid keys ([03] §1.2) produce
`Status::InvalidKey`.

The `Transport` abstraction (a zenoh adapter that provides put/get/queryable/subscriber) is
defined in [09_dependency_policy.md](09_dependency_policy.md) §3. Its Get timeout must be
strictly positive; successful Get returns after terminal reply completion with no subsequent
sink callback (ADR-0020). `ParamStore`/`ParamCache`/`StorageNode` do not expose raw zenoh-c
types in the public API. An injected `std::shared_ptr<Transport>` can be passed directly to
`ParamStore::Open`; configuration-aware Zenoh session creation remains an internal factory detail.

`Transport` also has an optional liveliness capability (ADR-0037 §D3): `SupportsLiveliness()`,
`DeclareLivelinessToken(key)`, and `DeclareLivelinessSubscriber(keyexpr, callback)`. The defaults
return `false` and `Status::InvalidArgument`, so existing custom Transports compile unchanged. A
liveliness subscriber always requests history and receives a `TransportSample` that carries only
the token key and its kind (`Put` when the token appears, `Delete` when it disappears). Its
callback can run inside a token declaration or withdrawal and must not block. The Zenoh Transport
provides the capability.

`Transport` also has an optional queryable-matching capability (ADR-0038):
`WaitForMatchingQueryable(keyexpr, deadline)` returns `true` once a queryable that matches
`keyexpr` is reachable and `false` when `deadline` passes first. An acknowledged write calls it with
`<prefix>/meta/ack/*` before its single submission, and a client query calls it with the same key
expression before the query (ADR-0039), because a Zenoh session can open before the StorageNode is
connected. The default returns `true` at once, so existing custom Transports compile unchanged and
submit and query without waiting. The Zenoh Transport provides the capability.

### 1.1 Status / Python Exception Mapping

| Status | C++ condition | Python exception |
|---|---|---|
| `Ok` | Success | None |
| `NotFound` | get target absent, nonexistent session | `sitos.NotFoundError` |
| `TypeMismatch` | Type conversion impossible, Bytes dtype/size mismatch | `sitos.TypeMismatchError` |
| `Timeout` | query does not complete within `ClientConfig::query_timeout` | `sitos.TimeoutError` |
| `Disconnected` | zenoh session disconnected, or an operation-specific disconnected condition | `sitos.DisconnectedError` |
| `ReadOnly` | put/delete through the library API to `snap/<sid>/**` | `sitos.ReadOnlyError` |
| `InvalidKey` | Key/scope/session id violates the grammar | `ValueError` |
| `InvalidArgument` | Invalid configuration or operation argument | `ValueError` |
| `Error` | Other implementation-dependent error (RocksDB status, etc.) | `sitos.SitosError` |
| `OutcomeUnknown` | StorageNode observed and attempted an acknowledged write but the StorageEngine contract cannot prove whether the effect occurred (ADR-0028; never `Timeout`, which is client-only) | `sitos.OutcomeUnknownError` |
| `StateLost` | A storage node refused a query because the Session's volatile parameter state was released or lost; returned from the typed query error reply (ADR-0036) | `sitos.StateLostError` |
| `CatalogUnavailable` | A storage node refused a catalog-dependent operation because its durable session catalog is unavailable; returned from the typed query error reply (ADR-0036) | `sitos.CatalogUnavailableError` |

Python `get(..., default=...)` does not raise for `NotFound` only; it returns default.
All other Status values are converted to exceptions.

`StorageNode::CreateSession` is an explicit exception to generic stopped-node status wording:
both `CreateSession(std::string_view)` overloads return `Status::InvalidArgument` with cause
`std::errc::invalid_argument` and an empty message when the node State is absent (after Stop) or
when a callback has captured a State whose lifecycle gate is already closed. This preserves
DEC-140-STOP-STATUS-002; other stopped-node operations retain their method-specific status.

## 2. ParamStore — Writes and Ad Hoc Reads

```cpp
class ParamStore {
 public:
  static Result<ParamStore> Open(ClientConfig config = {});
  static Result<ParamStore> Open(std::shared_ptr<Transport> transport,
                                 ClientConfig config = {});

  ParamStore(const ParamStore&) = delete;
  ParamStore& operator=(const ParamStore&) = delete;
  ParamStore(ParamStore&&) noexcept;
  ParamStore& operator=(ParamStore&&) noexcept;

  Result<ParamSubscription> Subscribe(std::string_view scope,
                                      std::string_view prefix,
                                      ParamCallback callback);

  struct WriteOptions {
    bool ack = true;
    std::chrono::milliseconds ack_timeout{3000};
  };

  Result<void> Put(std::string_view scope, std::string_view key,
                   const ParamValue& value);
  Result<void> Put(std::string_view scope, std::string_view key,
                   const ParamValue& value, WriteOptions options);
  template <ParamInput T>
  Result<void> Put(std::string_view scope, std::string_view key, T&& value);
  template <ParamInput T>
  Result<void> Put(std::string_view scope, std::string_view key, T&& value,
                   WriteOptions options);
  Result<void> PutBatch(std::string_view scope,
                        std::span<const BatchEntry> entries);
  Result<void> PutBatch(std::string_view scope,
                        std::span<const BatchEntry> entries, WriteOptions options);
  Result<void> Delete(std::string_view scope, std::string_view key);

  Result<ParamValue> Get(std::string_view scope, std::string_view key);
  template <SupportedParamType T>
  Result<T> Get(std::string_view scope, std::string_view key);
  Result<bool> Contains(std::string_view scope, std::string_view key);
  Result<void> List(std::string_view scope, std::string_view prefix,
                    const ListSink& sink);
};
```

`scope` is `"base"`, `"session/<sid>"`, or `"snap/<sid>"`. The public `Delete` API is
base-only; session Delete returns `Status::InvalidKey`, and snapshot writes return
`Status::ReadOnly`. Raw Transport DELETE remains supported for both base and session routes;
buffer DELETE is unsupported in v0.4. `Put` and `PutBatch` are acknowledged by default: they
submit one message and wait up to `WriteOptions::ack_timeout` (3000 ms by default) for the
StorageNode result. Within the same deadline, an acknowledged write first waits until a
StorageNode for the prefix is reachable (ADR-0038). It submits once after the wait, also when the
wait reaches the deadline or fails, and then polls for the result as before. Pass `WriteOptions{.ack = false}` for submission-only behavior. `Delete`
remains acknowledgement-free. Acknowledgement proves StorageNode application only, not ParamCache
visibility. `PutBatch` uses the canonical `:batch` key and sends one `sitos.v1.batch` message; an
empty valid batch sends no message.

`Get` and `List` first wait, within `ClientConfig::query_timeout`, until a StorageNode for the
prefix is reachable, and then query with the time left (ADR-0039). When no StorageNode is
reachable, they therefore report their result after about the full query timeout. `Get` waits for
synchronous Transport completion. Zero replies map to `NotFound`, while
`Contains` maps them to `Ok(false)`. `List` collects and validates all matching replies,
sorts relative keys lexicographically, then invokes the sink on the caller thread. A false
sink result is normal early termination; sink exceptions propagate unchanged. Raw prefixes
are used: `foo` matches `foo`, `foo/bar`, and `foobar`, while `foo/` matches descendants only.

### 2.1 ParamStore subscriptions

`Subscribe` accepts only `base` and syntactically valid `session/<sid>` scopes. It is delta-only:
it performs no initial Get/List. Matching PUT and DELETE samples produce owned relative-key
`ParamChange` events. Canonical `:batch` PUTs are fully validated before delivery and expand into
ordered individual PUT events, preserving duplicates. Unknown ordinary encodings are delivered as
BYTES; malformed known payloads, invalid batches, and unsupported paths are dropped with diagnostics.

`ParamSubscription` is move-only. Declaration-time samples are staged and drained only after
successful declaration. `Close()` is synchronous, idempotent, and callback-quiescent. It waits for
native callbacks, queued work, user callbacks, and diagnostics; no callback or LogSink call starts
after it returns. Callbacks are serialized per subscription but have no thread affinity. They may submit
nonblocking Put/PutBatch/Delete; ParamStore acknowledged writes must use `WriteOptions{.ack = false}`
because blocking reads and writes are forbidden in callbacks. They must not close/destroy the
subscription from inside its callback. Python callback dispatch is specified in
[05_api_python.md](05_api_python.md) §2.1.1 and §3.

## 3. StorageEngine / StorageNode — Storage Node Side

`StorageEngine`/`StorageReader` are as described in [02_architecture.md](02_architecture.md) §3.
Bundled engines:

```cpp
/// Zero dependencies. TakeSnapshot performs a full copy [X02]
class InMemoryEngine final : public StorageEngine { ... };

/// The PImpl-only public API is installed in both build modes. A functional implementation requires
/// SITOS_WITH_ROCKSDB=ON; the OFF build returns Status::Error with operation_not_supported.
/// TakeSnapshot consumes ADR-0004's O(1), copy-free native snapshot invariant [N02].
class RocksDBEngine : public StorageEngine {
public:
    static Result<std::unique_ptr<RocksDBEngine>> Open(const std::string& path);
};
```

`SyncCapability` has stable append-only values `kUnsupported = 0`, `kVolatileNoop = 1`, and
`kPowerLossDurable = 2`. `StorageEngine::GetSyncCapability()` and `StorageEngine::Sync()` are
non-pure virtual methods so existing custom derived engines that do not already declare a
same-signature member with an incompatible return type remain source-compatible and safely inherit
explicit unsupported behavior. A custom engine with such a collision must rename its old member and
implement the corresponding sitos override. The added virtuals change the C++ ABI, so all consumers
must rebuild against this sitos version.

A normal Put/Delete success means the mutation was applied. A persistent backend may make it
recoverable before it is disk-synchronized, but callers receive that stronger guarantee only after
successful Sync from an engine reporting `kPowerLossDurable`. Put, Delete, and Sync share one
engine-local linearizable mutation order. Sync covers successful mutations ordered before its
linearization point and need not cover an overlapping mutation ordered after it. There is no
implicit per-write synchronization.

InMemory reports `kVolatileNoop` and returns successful Sync after joining its in-process mutation
order; that capability never qualifies a durable synchronized Fence. A successfully opened
RocksDB-enabled engine reports `kPowerLossDurable`, keeps WAL enabled, uses unsynchronized ordinary
writes, and invokes `FlushWAL(true)` for Sync. A native non-OK return or exception after that
invocation maps to `OutcomeUnknown` unless definite non-effect is proven; a pre-invocation failure
is `Error`. Native causes and bounded diagnostics are retained, and sitos performs no automatic
retry. A standalone Sync is not declared inherently non-idempotent.

Engine owners must quiesce calls before destruction. Sync does not alter ADR-0033 snapshot lifetime
or filesystem-cleanup ownership. Hard-stop/reopen tests omit orderly destructors but do not emulate
physical power loss because the OS page cache remains; the durable guarantee depends on the combined
RocksDB, filesystem, OS, and hardware synchronization contracts.

The RocksDB-ON installed package reconstructs the exact RocksDB version used at build time. The
installed consumer validates configure and compile/link only; runtime deployment remains with the
application or package manager. Exact version equality is necessary but not sufficient for ABI
compatibility. See ADR-0033.

```cpp
struct SessionOptions {
    bool durable_buffers = false;
    bool ephemeral_buffers = false;
};

using DurableBufferEngineFactory =
    std::function<Result<std::unique_ptr<StorageEngine>>(std::string_view sid)>;

struct StorageNodeConfig {
    std::string prefix = "sitos";
    /// Diagnostic destination; nullptr explicitly disables logging.
    std::shared_ptr<LogSink> log_sink = DefaultLogSink();
    DurableBufferEngineFactory durable_buffer_engine_factory = {};
    /// Opt-in catalog mode (ADR-0036); requires RocksDB and an empty factory.
    std::optional<std::filesystem::path> durable_root = std::nullopt;
};

enum class SessionLifecycleState { kActive, kRetained, kOrphaned, kDeleting, kDeleteFailed, kDeleted };
enum class StorageNodeReadinessReason { kReady, kStopped, kCatalogUnavailable };
struct StorageNodeReadiness {
    bool ready = false;
    StorageNodeReadinessReason reason = StorageNodeReadinessReason::kStopped;
};

class StorageNode {
public:
    using Config = StorageNodeConfig;

    StorageNode() = default;
    explicit StorageNode(Transport& transport);
    Result<void> Start(std::shared_ptr<StorageEngine> engine, Config config);
    Result<void> Start(std::shared_ptr<StorageEngine> engine, Transport& transport,
                       Config config);

    // ---- session management (equivalent to SessionController) ----
    // The one-argument overload preserves the existing no-buffer behavior.
    Result<void> CreateSession(std::string_view sid);  // [F05]
    Result<void> CreateSession(std::string_view sid, SessionOptions options);  // [F05]
    Result<void> CloseSession(std::string_view sid);   // [F10]
    Result<SessionLifecycleState> RetainSession(std::string_view sid);  // ADR-0036
    std::vector<std::string> ActiveSessions() const;
    StorageNodeReadiness Readiness() const noexcept;   // ADR-0036

    void Stop() noexcept;   // quiesces callbacks, then undeclares queryable/subscriber

    StorageNode(const StorageNode&) = delete;
    StorageNode& operator=(const StorageNode&) = delete;
    StorageNode(StorageNode&&) = delete;
    StorageNode& operator=(StorageNode&&) = delete;
};

// Start declares the subscriber, admits callbacks, and declares the queryable last,
// so a reachable queryable means the node is ready (ADR-0040). A failed Start rolls
// back like Stop. Stop is idempotent and waits for callbacks already in flight.
```

`SessionOptions` enables durable buffers, ephemeral buffers, both, or neither. Stage #141
implements the exact `zenoh/bytes` buffer admission and keeps the one-argument overload's
parameter/session behavior unchanged. The exact lifecycle
contract is `absent → Creating → Active` for `CreateSession` and
`Active → Closing → absent` for `CloseSession`. Creation against `Creating` or `Closing` returns
`std::errc::operation_in_progress`; a duplicate `Active` creation retains
`std::errc::file_exists`. Close against `Creating` or `Closing` returns
`std::errc::operation_in_progress`, while missing Close retains
`std::errc::no_such_file_or_directory`. The creator commits only after verifying under
`session_mutex` that the same reservation still exists and remains `Creating`.

On a Transport with the liveliness capability, an `Active` Session holds one liveliness token,
`<prefix>/meta/live/session/<sid>/<generation_uuid>` (ADR-0037, [03] §7.2). `CreateSession`
declares it after the Session is active; `CloseSession`, `RetainSession`, and `Stop` withdraw it.
StorageNode declares and withdraws the token without holding the locks that guard the Session
table, the catalog, or request handling. The declaration and the withdrawal of one Session are
serialized: a `CloseSession` or `RetainSession` that races `CreateSession` waits for a declaration
in progress and withdraws the token before it returns, and after its commit no token is declared
for that generation. A liveliness callback that runs inside a declaration or withdrawal must not
call `Start`, `Stop`, `CloseSession`, or `RetainSession` on the node. A failed declaration is
logged as a warning and does not fail `CreateSession`; caches of that Session then report stale.

A node-level host factory creates at most one durable `StorageEngine` for each Session that enables
the durable capability; all durable keys in that Session share it. The factory result is uniquely
owned by the Session, and RocksDB types and filesystem paths remain outside this public API.
`Start` moves the factory from `StorageNodeConfig` into the callback-shared State before either
Transport declaration. Independent `CreateSession` calls may execute concurrently, so a factory
with mutable shared state must synchronize its own state. `CreateSession` uses that same State
generation, not a later or different node configuration. Creation reserves a non-queryable
`Creating` record before invoking the external factory, rolls back every resource already created
on failure, and publishes it as `Active` only after all resources are ready.

Only a valid, non-null engine may commit `Creating` to `Active`. For a Session requesting
durable buffers, a factory `Err` preserves its status, cause, and message. An empty factory,
`Ok(nullptr)`, or a factory exception fails with a non-OK Result; exceptions are contained. The
exact Status taxonomy for empty, null, and exception outcomes is defined by
DEC-56-FACTORY-FAILURE-001 and implemented in stage #141; it is not deferred to the final #56
integration. The non-commit path releases resources created by that attempt and removes only the
same `Creating` reservation, allowing same-SID retry.
The `session_mutex` is not held during external factory or engine operations, callback
quiescence, resource destruction, or logging. Close leaves a `Closing` record reserved until
callbacks quiesce and every Session-owned resource, including the durable engine, is released.
Same-SID lifecycle phase collisions do not wait and return
`std::errc::operation_in_progress`; admission quiescence is a separate required wait and may use
the gate's normal synchronization implementation. This contract does not prescribe
condition-variable internals. Physical directory removal is host-owned after return.

#### Retained-session catalog (ADR-0036)

Setting `durable_root` selects catalog mode. StorageNode then owns `<durable_root>/catalog`, one
exclusive RocksDB catalog, and `<durable_root>/sessions/<sid>/<generation_uuid>/`, one RocksDB store
for each durable-route Session incarnation. Catalog mode requires a RocksDB-enabled build. Combining
it with a `durable_buffer_engine_factory`, or passing an empty path, fails `Start` with
`InvalidArgument`. Without `durable_root`, the factory contract above is unchanged and has no
restart semantics. Ephemeral-only Sessions are never catalogued.

Every catalog transition is a synchronized write that happens before the change becomes visible:

* `CreateSession` with the durable route records `active`, then creates and opens the store. If
  opening fails, that generation goes through the deletion order and the call fails.
* `RetainSession` synchronizes the durable store, records `retained`, then releases the snapshot and
  overlay. Later `session`/`snap` reads return `StateLost`, and so do `SessionView` and parameter
  writes. Retain does not stop the running node's buffer receivers or fence dispatch. Repeating it
  returns `kRetained` without a write. An unknown sid returns `NotFound`. An ephemeral-only,
  orphaned, or closing Session, or a node without `durable_root`, returns `InvalidArgument`.
* `CloseSession` of a catalogued Session records `deleting`, quiesces admission as above, and
  releases every engine owner. It then removes only that generation's directory and records
  `deleted`. If removal fails, it records `delete_failed` with sanitized diagnostics (operation,
  category, and platform code; never paths) and returns `Error`. A later `CloseSession` retries.
  `CloseSession` also deletes a `retained`, `orphaned`, `deleting`, or `delete_failed` sid that the
  node no longer serves.
* A catalogued sid that is not `deleted` rejects `CreateSession` with `std::errc::file_exists`. A
  `deleted` tombstone stays until the same sid is created again with a new generation.

At `Start`, StorageNode opens and validates the catalog, then records a fresh instance id. It turns
every previous-instance `active` record into `orphaned`, and reopens `retained` and `orphaned`
stores for durable Get/List and `CloseSession` only; buffer writes to them are rejected. It resumes
`deleting` records, leaves `delete_failed` for an explicit retry, and logs unknown entries under
`sessions/` without serving or removing them. A `retained` or previously `orphaned` store that is missing or cannot be
opened is missing storage: the catalog latches unavailable instead of recreating it. Only a
Session orphaned at this `Start`, because the process stopped between its `active` record and its
store, is served as an empty store. It never recreates snapshots, overlays, ParamCache
state, or compute.

If the catalog cannot be opened (including a held lock or a catalog missing beside existing
stores), cannot be validated, or fails any write, the process latches it unavailable. `Start` still
succeeds, `Readiness()` reports `{false, kCatalogUnavailable}` for the rest of the process lifetime,
and `CreateSession` (every kind), `RetainSession`, `CloseSession`, and durable Get/List return
`CatalogUnavailable`. Base routes keep working. The node never repairs or replaces the catalog;
recovery is offline maintenance followed by a new `Start`. A stopped node reports
`{false, kStopped}`; a started node otherwise reports `{true, kReady}`.

The synchronous-reentrancy boundary applies to `DurableBufferEngineFactory` and `LogSink`: neither
may synchronously call `Stop`, destruction, or another waiting lifecycle operation on the same
StorageNode, or wait for a task or thread that does so. Non-blocking stop-request posting and
ordinary calls from an independent thread remain supported. The callback gate is unchanged.

`ActiveSessions()` takes the node callback-gate lease, then takes `session_mutex` and copies only
SIDs whose records are `SessionPhase::Active`. It releases `session_mutex` and the gate lease
before returning, retains no Session resources after enumeration, and never externally lists
`Creating` or `Closing` records.

Existing `KeyKind` enumerator values remain unchanged, and existing five-field positional
`ParsedKey` aggregate initialization remains valid because `buffer_class` is appended with a
`= std::nullopt` default. Five-element structured bindings and exhaustive `KeyKind` switches may
require source changes when they need to handle the new Buffer kind. The existing
`CreateSession(sid)` source call remains a distinct overload with member-pointer shape
`Result<void> (StorageNode::*)(std::string_view)`. Adding `durable_buffer_engine_factory` extends
the public `StorageNodeConfig` layout; no binary ABI compatibility is promised, and consumers must
rebuild against the updated library or package. Issue #56 adds no C++ or Python BufferPublisher or
BufferSubscriber API. The public C++ engine-factory API and SessionOptions boundary are implemented
in stage #141; no Python engine-factory API is added. Buffer values use the route-selected wire
contract in ADR-0032, not ParamStore or ParamCache APIs. The key API uses
`BufferClass { Durable, Ephemeral }`, appends `KeyKind::Buffer`, and exposes
`std::optional<BufferClass> ParsedKey::buffer_class`, engaged only for buffer routes.
`BuildBufferKey(prefix, sid, buffer_class, user_key)` returns
`<prefix>/buffers/<sid>/{durable,ephemeral}/<key>` and returns `std::nullopt` for invalid
components or an undefined enum value. Existing non-buffer parsed keys leave `buffer_class`
disengaged.

## 4. BufferPublisher — explicit buffer publication fences

> **Normative implementation:** Accepted ADR-0035 owns this public mechanism; Issue #107
> implements it.

```cpp
enum class FenceDurability { kApplied = 0, kSynced = 1 };
struct FenceReceipt {
  std::uint64_t through_publish_sequence;
  FenceDurability durability;
};

class BufferPublisher {
 public:
  static Result<BufferPublisher> Open(ClientConfig config, std::string_view session_id,
                                       BufferClass buffer_class);
  static Result<BufferPublisher> Open(std::shared_ptr<Transport> transport, ClientConfig config,
                                       std::string_view session_id, BufferClass buffer_class);
  Result<void> Push(std::string_view key, std::span<const std::byte> value);
  Result<FenceReceipt> Fence(FenceDurability durability,
                             std::chrono::milliseconds timeout);
};
```

`Open` validates the existing `ClientConfig`, queries exactly `meta/session/<sid>` with
`query_timeout`, and immutably binds the returned `generation_uuid`. Zero replies are `NotFound`;
wrong encoding, malformed payload/JSON, or an invalid or missing generation is `TypeMismatch`.
`Push` owns no caller memory after return and submits opaque `zenoh/bytes` values explicitly.
Applied fences are supported for both buffer classes; synced fences are locally
`InvalidArgument` for ephemeral publishers and require the durable synchronization capability.
A positive per-call timeout is required. Push/Fence calls are externally serialized in v1. Move
transfers identity; moved-from calls return `Disconnected`. Move assignment and destruction
quiesce callbacks, ignore late replies, and do not stop a shared StorageNode or Transport. A
non-OK result after marker submission disconnects the publisher; definite local validation before
marker submission does not. Custom `zenoh_config_json` is currently rejected by normal
BufferPublisher Open because the transport cannot prove that the required Fence QoS profile is configured. See ADR-0035. The
`std::span` view is borrowed
only for the duration of Transport::Put; callers may release or reuse memory after Push returns.

## 5. ParamCache — Subscriber-Side Hot Path

```cpp
class ParamCache {
 public:
  static Result<ParamCache> Open(ClientConfig config = {});
  static Result<ParamCache> Open(std::shared_ptr<Transport> transport,
                                 ClientConfig config = {});

  ~ParamCache();
  ParamCache(const ParamCache&) = delete;
  ParamCache& operator=(const ParamCache&) = delete;
  ParamCache(ParamCache&&) noexcept;
  ParamCache& operator=(ParamCache&&) noexcept;

  Result<void> Attach(std::string_view sid);
  void Detach() noexcept;
  bool IsStale() const noexcept;  // ADR-0037
};
```

Issue #18 provides only construction and attachment lifecycle. ParamCache attaches only to an
explicit syntactically valid session id. It does not perform a session-existence preflight: a
valid unknown or empty session may attach as an empty cache because the current protocol cannot
distinguish those cases. Attach declares the subscriber before synchronously fetching snapshot and
overlay data, buffers subscriber samples during the transaction, then drains that buffer and
switches to live mode atomically. Failed declarations, transport errors, malformed replies, and
invalid keys roll back all candidate state; a retry starts from detached state. Detach closes
callback admission, undeclares the subscription, waits for in-flight callbacks, and then clears
state. Base reads and writes use ParamStore's explicit `"base"` scope; ParamCache does not expose
or subscribe to a base attachment mode.

The internal cache uses immutable `shared_ptr<const ParamValue>` values and a shared mutex.
Issue #19 adds the Result-bearing local API and session-overlay writes:

```cpp
Result<std::shared_ptr<const ParamValue>> GetShared(std::string_view key) const;
template <SupportedParamType T> Result<T> Get(std::string_view key) const;
template <SupportedParamType T> Result<T> GetOr(std::string_view key, T fallback) const;
template <ParamSpanElement T> Result<SpanHandle<T>> GetSpan(std::string_view key) const;
Result<bool> Contains(std::string_view key) const;
Result<void> List(std::string_view prefix, const ListSink& sink) const;
Result<void> Put(std::string_view key, const ParamValue& value);
template <ParamInput T> Result<void> Put(std::string_view key, T&& value);
Result<void> PutBatch(std::span<const BatchEntry> entries);
```

Reads are cache-local and perform no Transport operation or payload deep copy. `List` uses raw
prefix semantics (`foo` includes `foo`, `foo/bar`, and `foobar`; `foo/` includes descendants),
sorts lexically, and invokes the caller's sink after releasing internal locks. `GetSpan` returns
a `SpanHandle` owning its immutable value through overwrite, Detach, move assignment, and cache
destruction. Writes submit to the attached session first, then apply locally on success; peers
receive updates asynchronously through the subscriber. Failed submission performs no local mutation.
Writes use per-cache last-serialized-wins ordering; there is no self-echo deduplication or global
ordering across caches. `PutBatch` preserves caller order and duplicate keys in one canonical
message, and is not reader-visible transaction isolation, so concurrent readers may observe
partial application. All APIs use the Result/Status model; `GetOr` substitutes only `NotFound`.
`WaitForLocalDelivery(std::chrono::milliseconds timeout)` waits until this cache's own subscriber
has processed every write admitted to its Transport lane before the ADR-0029 cache-target Fence
linearization point. The timeout is the total deadline and must be strictly positive; an oversized
positive value saturates instead of wrapping. Success proves initiating-cache subscriber
completion only: it does not prove peer-cache delivery, StorageNode acknowledgement, or storage
durability. It is not the same as the immediate local application an accepted write already
performs. Writes admitted after
that linearization point are excluded, one `Put` or non-empty `PutBatch` consumes one covered
sequence, and an empty covered prefix is valid. Exactly one marker is emitted and neither data nor
marker is ever resubmitted. At most one wait may be pending per attached cache: a second concurrent
call returns
`Status::InvalidArgument` with `std::errc::operation_in_progress` and emits no marker. No valid
completion before the deadline is `Status::Timeout`; a receiver-side failure preserves its exact
Status and message, including `OutcomeUnknown` and `Disconnected`. `Detach`, move assignment,
destruction, and Python `close` complete an admitted wait with `Status::Disconnected` and quiesce
before releasing state.

**Known issue: an update can be lost while processes are still connecting
([#248](https://github.com/tetsuh/sitos/issues/248)).** When another process writes to the
Session soon after it or the cache has started, an attached cache can miss that value for good. The
write is still acknowledged, because the StorageNode stored the value, and `IsStale()` stays false.
This is a defect in sitos, and it affects the default configuration. Until it is fixed, write
parameters before `Attach`, connect every writer and every cache to the StorageNode in Zenoh client
mode through `ClientConfig::zenoh_config_json`, or call `Detach` and `Attach` again to read the
current values. [05](05_api_python.md) §2.3 shows the configuration.

**Session liveness and recovery (Issue #20, ADR-0037).** `bool IsStale() const noexcept` is true
while the cache is attached and not bound to a live generation of its Session: the StorageNode
Session that served it was closed, retained, stopped, or became unreachable, or its liveliness
token has not been observed yet. The flag is advisory:

* Reads keep returning last-known values while stale, with the same results and cost as before.
* `Put`, `PutBatch`, and `WaitForLocalDelivery` are admitted as usual. The StorageNode is
  authoritative, so a write made while stale can be replaced when the cache is rebuilt.
* When an active Session with the same `sid` appears, one recovery worker thread per attached cache
  rebuilds the cache with the Attach sequence and swaps the result in atomically. `IsStale()`
  becomes false at the swap. A failed rebuild is retried at a fixed internal interval and is not
  reported to the caller.
* A call that races the swap completes as it does when it races `Detach`; a retry uses the new
  state. A rebuild starts a new attach generation, so an admitted `WaitForLocalDelivery` completes
  with `Status::Disconnected`.
* `Attach` to a Session whose token was not announced before its first read succeeds and starts
  stale; this includes a Session that does not exist yet. A failed liveliness declaration or worker
  start fails `Attach`.
* `Detach`, destruction, and move assignment stop the worker and may wait for one in-flight
  recovery read, at most `ClientConfig::query_timeout`.
* `IsStale()` returns false for a detached or moved-from cache, and always on a Transport without
  the liveliness capability, where nothing else changes. A cache attached to a StorageNode that
  declares no token stays stale.
## 6. SessionView — Read-Only Composite View

`SessionView` is the host-process facade for an active session. It is opened through the Result-based
factory and does not perform Transport operations or writes.

```cpp
class SessionView {
 public:
  static Result<SessionView> Open(const StorageNode& node, std::string_view sid);

  Result<ParamValue> Get(std::string_view key) const;
  template <SupportedParamType T> Result<T> Get(std::string_view key) const;
  template <SupportedParamType T> Result<T> GetOr(std::string_view key, T default_value) const;
  Result<bool> Contains(std::string_view key) const;
  Result<void> List(std::string_view prefix, const ListSink& sink) const;
};
```

Reads resolve overlay before snapshot and fall back only when the overlay key is absent. A malformed
selected payload returns `Status::Error`. `List` materializes and validates the merged set, sorts
keys lexically using raw-prefix matching, releases internal synchronization, and then invokes the
caller sink. `GetShared`, `GetSpan`, `Put`, `PutBatch`, and `Delete` are intentionally absent.
Large binary values belong to the route-selected `buffers/<sid>/durable/**` or
`buffers/<sid>/ephemeral/**` scopes described by ADR-0032. These routes are not SessionView data.

## 7. Thread-Safety Contract

| Class | Contract |
|---|---|
| `ParamValue` | Immutable. Can be freely shared |
| `ParamStore` | All methods may be called concurrently |
| `ParamCache` | Attach/Detach and local write sequencing are synchronized internally. Local reads are cache-only. `IsStale()` may be called concurrently with every other method. Each attached cache on a liveliness-capable Transport owns one recovery worker thread (ADR-0037) |
| `BufferPublisher` | Push/Fence are externally serialized in v1. Move assignment/destruction quiesce late callbacks; moved-from calls return `Disconnected`. |
| `StorageNode` | Ordinary independent-thread calls may run concurrently; `DurableBufferEngineFactory` and `LogSink` must not synchronously call `Stop`, destruction, or another waiting lifecycle operation on the same node, or wait for one |
| `SessionView` | All methods may be called concurrently. List callbacks run on the caller thread outside internal locks; re-entry and Stop from inside a sink are safe |
| ParamSubscription callback | Serialized per subscription with no thread affinity. Put/PutBatch must use `WriteOptions{.ack = false}`; Delete remains nonblocking. Blocking reads, acknowledged writes, Subscribe, subscription lifecycle, and Transport/session lifecycle operations are forbidden |

(END OF DOCUMENT)
