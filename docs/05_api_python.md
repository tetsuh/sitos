# sitos — Python API Specification

Package name: `sitos`. Issue #22 validates CPython 3.12 wheels: the
`manylinux_2_28_x86_64` production target on Ubuntu 24.04/Rocky Linux 10 and
non-publishing `win_amd64` development coverage. Other Python versions and formal Windows
publication are deferred. The package is a nanobind wrapper for the C++ core plus a thin
pythonic layer [P01].

## 1. Value Type Mapping

| payload v1 | Python (Get) | Python (types accepted by Put) |
|---|---|---|
| BOOL | `bool` | `bool` |
| S64 | `int` | `int` (`OverflowError` if outside the 64-bit range) |
| DP | `float` | `float` |
| STR | `str` | `str` |
| BYTES | `bytes` | `bytes` or supported NumPy arrays |

Issue #27 adds exact NumPy ndarray conversion and zero-copy `ParamCache.get_array`. NumPy 2.x is
required; NumPy 1.x is not supported. NumPy inputs must be C-contiguous, object-free, fixed-width
numeric or boolean arrays and are copied once into owned BYTES; shape and dtype are not serialized.
General buffer objects, `bytearray`, and `memoryview` remain rejected. Payload v1 does not carry
dtype or shape metadata ([03] §2.1).

## 2. API

### 2.0 Payload conversion foundation (Issue #22)

The initial Python wheel exposes only the payload-v1 conversion helpers. They are intentionally
small and form the shared foundation for later ParamStore, ParamCache, and SessionView bindings.

```python
import sitos

payload = sitos.encode_value(240.0)  # type tag + little-endian payload-v1 body
value = sitos.decode_value(payload)  # -> 240.0
```

`encode_value` accepts `bool`, signed-64-bit-range `int`, `float`, `str`, `bytes`, and exact NumPy
ndarrays with supported C-contiguous, object-free, fixed-width numeric or boolean dtypes. Array
input is copied once into owned BYTES; shape and dtype are not serialized. Integers outside the
signed 64-bit range raise `OverflowError`; unsupported input raises `TypeError`. `decode_value`
accepts only `bytes` and raises `ValueError` for malformed, truncated, overlong fixed-width,
unknown-tag, or
invalid UTF-8 payloads. Existing codec behavior is preserved, including canonical NaN encoding and
nonzero BOOL decoding. General buffer-protocol inputs remain unsupported.

### 2.1 ParamStore

Issue #23 provides a non-callback Python facade over the synchronous C++ ParamStore. Issue #17
adds acknowledged writes with C++-matching options.
Each instance opens and owns its own Transport/session from `zenoh_config_json`; raw session or
Transport sharing is not part of this API. `query_timeout_ms` is a positive integer in the same
milliseconds unit as C++ `ClientConfig`. `get`, `contains`, and `list` first wait, within that
timeout, until a StorageNode for the prefix is reachable (ADR-0039); with no reachable node they
report "not found" or an empty list after about the full timeout.

```python
import sitos

with sitos.ParamStore(prefix="sitos", zenoh_config_json=None,
                      query_timeout_ms=5000) as store:
    store.put("base", "recon/fov", 240.0)  # acknowledged by default
    store.put_batch("base", [("recon/fov", 240.0), ("recon/kernel", "sharp")],
                    ack=True, ack_timeout_ms=3000)
    store.delete("base", "recon/tmp")

    value = store.get("base", "recon/fov")           # automatic Python type
    value = store.get("base", "recon/fov", type=int) # C05 numeric conversion
    exists = store.contains("base", "recon/fov")
    rows = list(store.list("base", "recon"))         # eager owned snapshot
```

`put_batch` also accepts a Mapping. Pair iterables preserve caller order and duplicate keys;
all entries are validated before one wire submission. `put` and `put_batch` acknowledge the
StorageNode by default and submit data exactly once. Within `ack_timeout_ms`, an acknowledged write
first waits until a StorageNode for the prefix is reachable (ADR-0038); it submits once after the
wait, also when the wait reaches the deadline or fails. Pass `ack=False` for
submission-only behavior;
`ack_timeout_ms` is still checked as an integer but its positivity is ignored in that mode. The
option arguments are keyword-only, `ack` must be an exact bool, and `ack_timeout_ms` must be a
representable non-bool signed 64-bit integer; positive timeout is required when `ack=True`. `list` eagerly
queries, validates, sorts, and materializes owned `(relative_key, value)` pairs before returning
an iterator.

ParamStore exports `sitos.SitosError` and its `NotFoundError`, `TypeMismatchError`,
`TimeoutError`, `DisconnectedError`, `ReadOnlyError`, `OutcomeUnknownError`, `StateLostError`,
and `CatalogUnavailableError` subclasses (`OutcomeUnknownError` maps `Status::OutcomeUnknown`
under ADR-0028; `StateLostError` and `CatalogUnavailableError` map `Status::StateLost` and
`Status::CatalogUnavailable`, which a storage node reports with the ADR-0036 typed query error
reply). Missing values raise
`sitos.NotFoundError`, unless an explicit `default` is supplied; the default is returned unchanged
only for NotFound. Type conversion failures raise `sitos.TypeMismatchError`; timeout,
disconnection, and read-only failures raise their corresponding subclasses. `Status::Error` raises
`sitos.SitosError`, while invalid keys and arguments raise built-in `ValueError`. `close` is
idempotent, rejects later calls, and allows already-admitted native operations to finish safely.
Issue #17 maps acknowledged remote statuses, including
`OutcomeUnknownError`, and releases the GIL around the complete synchronous write and ACK polling.

#### 2.1.1 Subscriptions (Issue #26)

```python
def on_change(change: sitos.ParamChange) -> None:
    print(change.kind, change.key, change.value)   # "put"/"delete", relative key, None on delete

with sitos.ParamStore(prefix="sitos") as store:
    with store.subscribe("base", "recon/", on_change) as subscription:
        ...                                         # subscription.close() is idempotent
```

`subscribe(scope, prefix, callback)` wraps the C++ `ParamStore::Subscribe` contract
([04_api_cpp.md](04_api_cpp.md) §2.1, ADR-0030): `base` and `session/<sid>` scopes, raw-prefix
matching, delta-only delivery, canonical batches expanded in encoded order with duplicates
preserved, and unknown encodings delivered as `bytes`. A non-callable callback raises
`TypeError`; an invalid scope or prefix raises `ValueError`, as does subscribing on a closed store.
The callback receives one read-only `sitos.ParamChange` whose `kind` is the string `"put"` or
`"delete"` (DEC-26-001).

Each subscription owns one daemon dispatcher thread (DEC-26-002). Native delivery only appends to
an unbounded FIFO, so zenoh threads never block on Python and never take the GIL; the dispatcher
drains the queue holding the GIL and calls the callback serially. Nothing is dropped, and there is
no backpressure: a callback slower than the update rate grows the queue without bound (DEC-26-003).
Because callbacks run on the dispatcher thread rather than a native thread, they may call `get`,
`list`, acknowledged `put`/`put_batch`, and other ParamStore operations; a blocking call only
delays this subscription's later notifications. An `Exception` raised by a callback, or by
converting a change (for example a STR value that is not valid UTF-8), is logged with its traceback
through `logging.getLogger("sitos")`, that change is skipped, and dispatch continues (DEC-26-005).
A `BaseException` such as `SystemExit` ends the dispatcher and closes the subscription.

`Subscription.close()` stops native delivery, discards changes that have not started, waits for an
in-flight callback with the GIL released, and returns only when no further callback can start
(DEC-26-004). Called from the subscription's own callback, it returns without waiting. Closing
another subscription from a callback waits for that subscription's in-flight callback, so two
callbacks must not close each other's subscriptions. A subscription stays active until it or its
store is closed; destroying a ParamStore object without `close()` does not close them.
`ParamStore.close()` closes every subscription of that store, then the store. At interpreter exit an
`atexit` handler closes every live subscription and joins every dispatcher thread, including one
whose callback is still running after closing its own subscription; `subscribe` then raises
`RuntimeError` (DEC-26-007). Error handling is kept minimal (DEC-26-011): concurrent `close()`
calls, Ctrl-C during `close()` or exit (DEC-26-010), failing logging handlers, fork, and
subinterpreters are not supported while subscriptions are live.

### 2.2 BufferPublisher

> **Normative implementation:** Accepted ADR-0035 owns this public mechanism; Issue #107
> implements it.

`BufferPublisher` mirrors the C++ explicit byte-publication API. Construction binds one active
Session generation by querying `meta/session/<sid>` with the configured query timeout, after
waiting within that timeout until a StorageNode for the prefix is reachable (ADR-0039); a missing
reply raises `NotFoundError`, while malformed metadata raises `TypeMismatchError`. `push` accepts `bytes`, supported contiguous fixed-width NumPy arrays, and contiguous
buffer-protocol objects, copying the value before returning; non-contiguous arrays are rejected.
`fence` takes `FenceDurability.APPLIED` (stable value 0) or `.SYNCED` (stable value 1) and a
positive timeout in seconds, returning a `FenceReceipt` with `through_publish_sequence` and
`durability`. Synced fences are invalid for an ephemeral publisher. A non-OK fence after marker
submission disconnects the publisher. Push/Fence are externally serialized; destruction releases
native state without stopping shared StorageNode/Transport objects. Custom `zenoh_config_json` is
currently rejected by normal BufferPublisher Open because the transport cannot prove that the
required Fence QoS profile is configured. See ADR-0035.

A `BufferPublisher` needs a Session whose buffer route for its class is enabled by a C++
`StorageNode` (docs/04 §3); Sessions created by the Python `StorageNode` have none (§2.4). With a
disabled route, `push` still returns normally: the StorageNode drops each value with a warning, and
only `fence` reports the failure. A publisher that never fences is not told that its values were
not applied.

```python
publisher = sitos.BufferPublisher("sid", sitos.BufferClass.DURABLE)
publisher.push("images/0001", b"owned bytes")
receipt = publisher.fence(sitos.FenceDurability.SYNCED, timeout=2.0)
```

### 2.3 ParamCache

Issue #24 provides a non-callback, session-only Python facade over C++ ParamCache under ADR-0022 and
ADR-0023. Each instance opens and owns its Transport/session from `zenoh_config_json`; it has no
`attach_base` or raw Transport-injection API. `query_timeout_ms` is a positive integer used by the
initial snapshot and overlay fetches; each fetch first waits, within that timeout, until a
StorageNode for the prefix is reachable (ADR-0039).

```python
with sitos.ParamCache(prefix="sitos", zenoh_config_json=None,
                      query_timeout_ms=5000) as cache:
    cache.attach(sid)                              # Fetch snapshot + overlay
    fov = cache.get("recon/fov", default=240.0)
    count = cache.get("recon/count", type=int)    # C05 numeric conversion
    cache.put("recon/progress", 0.5)
    cache.put_batch([("recon/a", 1), ("recon/a", 2)])
    exists = cache.contains("recon/fov")
    rows = list(cache.items("recon"))             # Eager owned local snapshot
    outdated = cache.stale                         # Advisory Session liveness (ADR-0037)
    cache.detach()                                 # Re-attach remains possible
```

`put_batch` accepts either a Mapping in iteration order or an iterable of two-item pairs. Pair
iterables preserve order and duplicate keys; every entry is materialized and validated before one
canonical `:batch` submission. Successful non-empty writes submit first and then immediately apply
to the initiating cache. For duplicate keys, the last value serialized through each cache's local
sequencing path wins independently in the initiating cache and asynchronously updated peers. There
is no global publisher order or self-echo deduplication. Peer delivery is asynchronous, and success
is not an Issue #99 delivery barrier. Empty batches succeed without submission.

Reads and `items` are cache-local and perform no wire request. `items` uses raw-prefix matching,
lexical ordering, and returns an iterator over an eager owned snapshot that remains usable after
detach or close. Missing values, typed conversion, and Status exceptions use the same contract and
exception classes as ParamStore.

**Known issue: an update can be lost while processes are still connecting
([#248](https://github.com/tetsuh/sitos/issues/248)).** When another process writes to the
Session soon after it or the cache has started, an attached cache can miss that value for good. The
write is still acknowledged, because the StorageNode stored the value; `stale` stays `False`, and no
error is raised. Later updates arrive, but the missed one stays missing. This is a defect in sitos,
and it affects the default configuration. Until it is fixed, use one of these workarounds:

* **Write before `attach`.** `attach` reads every value that the StorageNode has already
  acknowledged, so parameters written before the reader attaches are not affected.
* **Connect in client mode.** When values change while caches are attached, connect every writer and
  every cache to the StorageNode as Zenoh clients. Each update then passes through the StorageNode.
  No loss was observed in this mode.
* **Attach again.** `detach` and `attach` again to read the current values from the StorageNode.

```python
import json

ENDPOINT = "tcp/127.0.0.1:7447"  # choose a free port; use a reachable address across hosts
NODE = json.dumps({"mode": "peer", "listen": {"endpoints": [ENDPOINT]}})
CLIENT = json.dumps({"mode": "client", "connect": {"endpoints": [ENDPOINT]}})

# Each object runs in its own process.
node = sitos.StorageNode(sitos.InMemoryEngine(), prefix="demo", zenoh_config_json=NODE)
store = sitos.ParamStore(prefix="demo", zenoh_config_json=CLIENT)
cache = sitos.ParamCache(prefix="demo", zenoh_config_json=CLIENT)
```

Do not pass `CLIENT` to a `BufferPublisher`, which rejects a custom configuration (§2.2).

`detach` is idempotent and native-quiescent while leaving the object reusable. `close` is
idempotent, terminal, stops new operation admission, waits for already-admitted binding operations,
and returns
only after owned native resources are released. Operations after close raise
`ValueError("ParamCache is closed")`; a harmless repeated `detach` is permitted.

`ParamCache.wait_for_local_delivery(*, timeout_ms)` mirrors the C++
`WaitForLocalDelivery` exactly, including covered-prefix, one-pending-wait, and result semantics.
`timeout_ms` is required, keyword-only, a non-`bool` integer inside the C++ millisecond range, and
strictly positive; the binding releases the GIL for the complete native wait and raises the existing
exception types, so a receiver-side `OutcomeUnknown` raises `OutcomeUnknownError`, an admitted wait
cancelled by `detach`/`close` or Transport-generation replacement raises `DisconnectedError`, and an
unobserved completion raises `TimeoutError`. A new call after `detach` raises `ValueError`; `close`
cancels an admitted wait before draining binding operations, so a blocked wait is released promptly
instead of consuming its timeout. A Python ParamCache recovers automatically after its StorageNode Session is lost and re-created
(Issue #20, ADR-0037): reads return last-known values in between, and `detach`/`close` may wait for
one in-flight recovery read. The read-only `ParamCache.stale` property (Issue #201) returns the C++
`IsStale()` flag: `True` while the attached cache is not bound to a live generation of its Session,
for example after the Session was closed or its StorageNode stopped, and `False` again once the
rebuild from the re-created Session completes. The flag is advisory; reads and writes behave the
same while it is `True`. It is `False` for a detached or closed cache and never raises. ParamCache
has no callback surface; a ParamCache notification API would need its own Issue (DEC-26-006).
Issue #27 provides
`ParamCache.get_array(key, *, dtype=...)` as a one-dimensional,
read-only zero-copy view over immutable cached BYTES. It accepts fixed-width numeric and boolean
NumPy dtypes, preserves explicit byte order without conversion, and does not infer or serialize
shape. The array keeps the exact cached value alive across overwrite, detach, close, and cache
destruction.

### 2.4 StorageNode / Engines (Issue #25)

```python
engine = sitos.InMemoryEngine()  # opaque StorageNode-owned engine

with sitos.StorageNode(engine, prefix="sitos", zenoh_config_json=None) as node:
    node.create_session(sid)
    node.close_session(sid)
    node.active_sessions()                # -> sorted list[str]
```

`StorageNode` starts during construction and `stop()` is terminal, idempotent, and quiescent.
The binding opens and owns its Zenoh transport; raw Transport/session injection is not public.
`InMemoryEngine` exposes no direct CRUD methods. RocksDB implementation belongs to Issue #8;
publication/distribution readiness belongs to Issue #35. Custom Python engines are §2.4.1. Any
other `engine` argument raises `TypeError`.

Sessions created by the Python `StorageNode` have no buffer routes: `create_session(sid)` maps to
the one-argument C++ overload, which enables neither durable nor ephemeral buffers. Buffers need a
C++ `StorageNode` whose `CreateSession(sid, SessionOptions)` enables the route, plus a durable
buffer engine factory or `durable_root` for durable buffers (docs/04 §3). A Python `BufferPublisher`
can publish to such a node (§2.2).

Independent StorageNode, ParamStore, and ParamCache sessions must run in separate processes while
using the pinned zenoh-c 1.9.0 runtime. Same-process independently opened sessions are unsupported.

#### 2.4.1 Custom Python engines (Issue #28)

```python
class DictEngine(sitos.StorageEngine):
    def __init__(self):
        self._lock = threading.Lock()
        self._data = {}

    def get(self, key):                   # -> bytes | None
        with self._lock:
            return self._data.get(key)

    def list(self, prefix):               # -> Iterable[tuple[str, bytes]], any order
        with self._lock:
            return [(k, v) for k, v in self._data.items() if k.startswith(prefix)]

    def put(self, key, value):            # return False (or raise) to report failure
        with self._lock:
            self._data[key] = value

    def delete(self, key):                # deleting an absent key succeeds
        with self._lock:
            self._data.pop(key, None)

with sitos.StorageNode(DictEngine(), prefix="sitos") as node:
    ...
```

A `sitos.StorageEngine` subclass implements the C++ `StorageEngine` contract
([04_api_cpp.md](04_api_cpp.md) §3) in Python (DEC-28-001):

* Keys are relative strings and values are opaque payload bytes.
* `put` and `delete` report failure only by returning `False` or raising.
* `get` returns exactly `bytes` or `None`.
* `list` returns `(str, bytes)` tuples, in any order, for unique keys under the prefix. The
  engine is responsible for uniqueness and the prefix; sitos does not check them (KISS, see the
  DEC-28-003 refinement on #28). sitos materializes the whole result, rejects an entry that is not
  a `(str, bytes)` tuple, and delivers the entries in ascending key order before any native
  consumer runs (DEC-28-003).

An exception raised by an engine method is logged with its traceback on
`logging.getLogger("sitos")` and treated as an engine failure: writes fail, acknowledged writes
report `OutcomeUnknown`, and a failed read produces no query reply (DEC-28-002).

An engine may implement `take_snapshot()` returning a `sitos.StorageReader` (`get` and `list`);
otherwise sitos copies every entry through `list` when a session is created, which isolates the
snapshot from later writes (N03, DEC-28-004). A `take_snapshot` attribute, when present, must be
callable. Python engines report `SyncCapability::kUnsupported` and offer no synchronization barrier
(DEC-28-005).

StorageNode calls the engine from zenoh threads. Each call acquires the GIL, and calls can arrive
concurrently, so the engine must protect its own state (DEC-28-006). StorageNode binding methods
release the GIL around native node work. Python engines suit prototypes and tests; prefer a C++
engine for production throughput.

At interpreter exit, an `atexit` handler stops every StorageNode that uses a Python engine before
finalization begins. Stopping waits for every in-flight engine call, including one that is still
waiting for the GIL, which the handler releases while it waits; this stop is what keeps engine calls
out of a finalizing interpreter. The adapter's own finalization check is only a best-effort
backstop. Starting such a node during interpreter shutdown raises `RuntimeError` (DEC-28-007). The
node's reference to the engine is released with the GIL held. Error handling is kept minimal
(DEC-26-011): abnormal cases such as constructing a node on a daemon thread during interpreter exit
are not supported.

### 2.5 SessionView (Issue #25)

`SessionView` is a read-only, owned view over the StorageNode session overlay and snapshot.
It exposes exact built-in typed reads, absence-only defaults, `contains`, and eager lexical
`items` snapshots:

```python
view = node.session_view(sid)
value = view.get("recon/fov", default=240.0)
count = view.get("recon/count", type=int)
exists = view.contains("recon/fov")
rows = list(view.items("recon"))
```

`items` uses raw-prefix semantics, resolves overlay before snapshot, validates and sorts all values
before constructing Python objects, and returns an owned iterator. Only an iterator already returned
by `items` remains usable after session close or node stop; subsequent reads through that
`SessionView`, including later `items` calls, report the documented lifecycle errors. `put`,
`put_batch`, `delete`,
callbacks, spans, NumPy, and zero-copy APIs are intentionally not part of SessionView.
Large binary values use the disk-backed buffers API, not the session overlay or ParamCache.

### 2.6 Source-only examples (Issue #32)

The repository provides `examples/python/quickstart.py`, `examples/python/numpy_lut.py`, and
`examples/python/raw_zenoh.py` as source-only tutorials. They are not installed into the wheel and do not add package entry points.
The quickstart and LUT examples use `multiprocessing.get_context("spawn")`: the coordinator owns
no sitos object, and separate node, writer, and cache processes each own at most one Zenoh session.
Independent `StorageNode`, `ParamStore`, and `ParamCache` objects in one process remain unsupported
with the pinned zenoh-c 1.9.0 runtime. The examples use default local discovery, unique prefixes and
session IDs, bounded Pipe handshakes, and failure-safe child cleanup. A successful ParamStore
`put` acknowledges StorageNode application once; examples observe ParamCache visibility separately
without resubmitting.

`numpy_lut.py` uses a caller-supplied `<f4` dtype and demonstrates a one-dimensional read-only
zero-copy view over cached BYTES. Payload v1 does not transport shape or dtype metadata, and the
example makes no inference or zero-copy submission claim. `raw_zenoh.py` requires the test/example
installation `eclipse-zenoh==1.9.0`, uses only Zenoh, `struct`, and the standard library in its raw
role, and verifies the canonical `zenoh/bytes;sitos.v1` payload-v1 representation without importing
`sitos`. The raw dependency is not a `sitos` runtime dependency.

## 3. GIL and Thread Design [P04]

* zenoh threads in the C++ core do not acquire the GIL, except to call a Python storage engine
  (see the last bullet)
* Notifications to Python callbacks are one-way: “C++-side queue → dedicated Python dispatch
  thread (acquires the GIL)”. zenoh threads never block waiting for the GIL. Each ParamStore
  subscription owns one unbounded queue and one daemon dispatcher thread (§2.1.1); native
  callbacks capture only the queue, never a Python object
* ParamCache `get`, `contains`, and `items` are local C++ reads and keep the GIL. `items`
  materializes into C++-owned storage before constructing Python tuples
* Client Open, Attach, Detach, terminal Close/destruction, Put, and PutBatch release the GIL while
  native work may block. Python input conversion and result construction occur with the GIL held
* `ParamCache.get_array` retains the GIL while validating dtype and constructing the NumPy view;
  its ndarray owner releases only a C++ shared owner and never calls Python from a native callback
* In a StorageNode that uses a Python engine (§2.4.1), zenoh threads acquire the GIL for each
  engine call and copy the result before releasing it and running native consumers. StorageNode
  binding methods release the GIL around native node work, and C++ engines are recommended for
  production use

## 4. Type Stubs and Documentation

* Issue #27 installs `py.typed` and public `sitos/*.pyi` stubs and verifies them with blocking mypy;
  pyright remains nonblocking/deferred
* docstrings must match the content of the C++ Doxygen comments
* Include an interoperability example in README for “talking to sitos with zenoh-python only” [C03]:

```python
import zenoh, struct
session = zenoh.open(zenoh.Config())
# DP in sitos payload v1 (type tag 2 + double LE)
session.put("sitos/base/recon/fov", bytes([2]) + struct.pack("<d", 240.0),
            encoding=zenoh.Encoding.ZENOH_BYTES.with_schema("sitos.v1"))
```

## 5. Packaging Requirements (Reference)

Wheel structure and build are described in [06_build_test_packaging.md](06_build_test_packaging.md).
The standard wheel installed by `pip install sitos` bundles InMemoryEngine + zenoh-c,
and has only NumPy as an additional runtime dependency (simplified as a required dependency,
not optional `sitos[numpy]`) [P03].

(END OF DOCUMENT)
