---
uid: Abyss.Contribute.Code.Backend.DI.ContextInjectionDeepDive
---

# Ambient Context Overrides — Deep Dive Architecture

[!include["_contributors-only.md"](../../_contributors-only.md)]

This document explains how ambient context overrides work under the hood across
`ContextualServiceProvider` (`ISysServiceProvider`), `AmbientOverrideTracker`,
`OverrideService<T>`, and `Ctx<T>` on top of
`Microsoft.Extensions.DependencyInjection` (MS.DI).

## 1. Architectural Overview & Why a Wrapper Exists

Standard `Microsoft.Extensions.DependencyInjection` resolves services from a
`ServiceProvider` or a scope (`ServiceProviderEngineScope`). MS.DI has no built-in
concept of an `AsyncLocal`-scoped override stack that can be pushed and popped with
`IDisposable` during a logical flow.

To bridge this without rewriting MS.DI's container or scope engine, the architecture
splits responsibilities into four parts:

1. **`AmbientOverrideTracker`:** Holds the live per-flow override chain in an
   `AsyncLocal<Entry?>` singly-linked list, plus helpers to push, look up, count, format
   paths, and merge override chains.

2. **`OverrideService<TService>`:** Provides the typed entry point (`Use(...)`,
   `UseIfNotOverridden(...)`, `Register(...)`, `CurrentFactory`, `OverrideCount`,
   `OverridePath`) backed by a unique static `Key` object per closed generic type
   `TService`.

3. **`ContextualServiceProvider` (`ISysServiceProvider`):** Wraps an underlying MS.DI
   `IServiceProvider` (root or scoped), intercepts key framework interfaces and
   `ISysServiceProvider` requests, and ensures captured overrides are temporarily applied
   around `_inner` resolutions when needed.

4. **`Ctx<TService>`:** A transient wrapper that adapts
   `OverrideService<CtxValue<TService>>` into a clean contextual value (`Value`,
   `ValueOrNull`, `ValueOptional`, `IsSet`) with `.Use(...)` helpers.

### Key Design Principle: `_inner` Still Instantiates Services

`ContextualServiceProvider` does **not** maintain a separate service registry or
instantiate services itself. `_inner` (MS.DI's provider or scope) remains responsible for
constructing objects, injecting constructor parameters, enforcing `Transient` / `Scoped` /
`Singleton` lifetimes, and resolving keyed services.

`ContextualServiceProvider`'s job is to ensure that when `_inner` runs a factory delegate
or constructor activator, the right override chain is present in
`AmbientOverrideTracker.Current` for that call.

## 2. `AmbientOverrideTracker` & the `AsyncLocal` Linked List

### Why an `AsyncLocal` Singly-Linked List?

`AsyncLocal<T>` automatically flows values across `await` continuations within the same
async execution flow, while isolating sibling flows and parent/child async branches
according to `ExecutionContext` semantics.

Storing entries as an immutable-style singly-linked list (`Entry` pointing to `Parent`)
makes pushing and popping cheap and predictable:

* **Push (`Use(...)`):** Reads `previous = _current.Value`, computes
  `nextDepth = (previous?.Depth ?? 0) + 1`, sets
  `_current.Value = new Entry(key, factory, previous, nextDepth, callerName, hint)`, and
  returns a `Scope(previous)`.

* **Pop (`Scope.Dispose()`):** Restores `_current.Value = previous` (guarded so calling
  `Dispose()` more than once is idempotent).

### Identity Keys (`new object()`)

Each closed type `OverrideService<TService>` defines:


```csharp
private static readonly object Key = new();

```

Because `AmbientOverrideTracker` matches entries using `ReferenceEquals(node.Key, key)`:

* Two different service types can never collide on `Key`.

* Walking from `_current.Value` down `.Parent` and returning the first
  `ReferenceEquals(node.Key, key)` match naturally implements **innermost-wins
  shadowing** when the same `TService` is overridden multiple times in nested `using`
  blocks.

### Diagnostics: `OverrideCount` and `OverridePath`

* **Total depth vs. per-type count:** `_current.Value?.Depth ?? 0` gives the total active
  stack depth across all service types in `O(1)`. Walking the chain and counting
  `ReferenceEquals(node.Key, key)` gives the per-type override count for
  `OverrideService<TService>.OverrideCount` without polluting counts across unrelated
  services.

* **Path formatting:** Walking `_current.Value` via `.Parent` visits entries from
  **innermost to outermost**. Reversing the collected labels before joining produces
  **outermost-to-innermost** order (`Outer -> Inner`), matching how nested `using` blocks
  were entered.

## 3. Capturing and Merging Overrides in `ContextualServiceProvider`

### Why Snapshots Exist

Sometimes a `ContextualServiceProvider` (or a lazy/deferred consumer holding one) is
created inside an override block and resolved later—or resolved in a context where
another override block is active.

When a `ContextualServiceProvider` is constructed:


```csharp
private readonly IServiceProvider _inner;
private readonly AmbientOverrideTracker.Entry? _capturedOverrides;

```

It captures `AmbientOverrideTracker.Current` at construction time.

### How `ExecuteWithOverrides` Works

When resolving a service or keyed service through `ContextualServiceProvider`:

1. If `_capturedOverrides is null`, no snapshot overrides were captured when this
   provider was created, so it delegates directly to `_inner` using whatever is currently
   live in `AmbientOverrideTracker.Current`.

2. If `_capturedOverrides is not null`, it inspects `current = AmbientOverrideTracker.Current`:

   * If `current is null`, `effective = _capturedOverrides`.

   * Otherwise, `effective = AmbientOverrideTracker.Merge(current, _capturedOverrides)`.

3. It saves `previous = AmbientOverrideTracker.Current`, sets
   `AmbientOverrideTracker.Current = effective`, runs the underlying `_inner` resolution
   inside a `try`, and restores `AmbientOverrideTracker.Current = previous` in `finally`.

### How `Merge(baseChain, overlay)` Combines Chains

Because both chains are singly-linked lists pointing toward `null` (or a shared ancestor),
naive concatenation could duplicate shared tail nodes or leave stale `Depth` values.
`Merge` walks the overlay chain and prepends unique nodes onto `baseChain` while
recomputing `Depth` from the new `Parent`:

* If `overlay is null`, return `baseChain`.

* If `baseChain is null` or `ReferenceEquals(overlay, baseChain)`, return `overlay` in `O(1)`.

* Otherwise, recursively walk `current.Parent` until hitting `null` or
  `ReferenceEquals(current.Parent, baseChain)`, then construct new `Entry` nodes chained
  onto `baseChain` with `Depth = parent.Depth + 1`.

## 4. Special Cases in `GetService`, `GetKeyedService`, and `CreateScope`

### Short-Circuiting Framework Interfaces Only

In `GetService(Type serviceType)`:


```csharp
if (serviceType == typeof(IServiceProvider) ||
    serviceType == typeof(IKeyedServiceProvider) ||
    serviceType == typeof(IServiceScopeFactory))
{
    return this;
}

```

Returning `this` for these three interfaces prevents MS.DI extension methods (such as
`GetKeyedServices<T>()` or `CreateAsyncScope()`) and `ActivatorUtilities` from falling
through to `_inner` and receiving MS.DI's raw internal container/scope, which would bypass
override restoration.

### Why `ContextualServiceProvider` and `ISysServiceProvider` Are *Not* Short-Circuited

Neither `typeof(ContextualServiceProvider)` nor `typeof(ISysServiceProvider)` is in the
`return this;` guard:

* Requesting `ISysServiceProvider` (or `ContextualServiceProvider`) allows MS.DI to
  construct a **fresh `ContextualServiceProvider` snapshot** at that point in time,
  capturing `AmbientOverrideTracker.Current` as it exists *now*.

* When `serviceType == typeof(ISysServiceProvider)` is handled, merging
  `_capturedOverrides` with `AmbientOverrideTracker.Current` preserves earlier captured
  overrides while adding any newly pushed overrides.

### Scopes (`CreateScope` / `IServiceScopeFactory`)

`ContextualServiceProvider` does **not** implement `IDisposable` because it is registered
as `Transient` and does not own `_inner` (making a `Transient` service `IDisposable` in
MS.DI also causes MS.DI to track/pin instances until scope/root disposal).

Instead, `CreateScope()` creates a `ContextualServiceScope` wrapping `_inner.CreateScope()`
and passing the merged override chain into the scoped `ContextualServiceProvider`.
Disposing the `ContextualServiceScope` (sync or async) disposes `_innerScope` and all
scoped services created within that scope.

## 5. How `Ctx<TService>` Works Under the Hood

`Ctx<TService>` is a thin, self-contained layer built on top of
`OverrideService<TService>` rather than a separate tracking mechanism.

### The `CtxValue<TService>` Trick

`Ctx<TService>` stores its override under `OverrideService<CtxValue<TService>>` rather
than `OverrideService<TService>` directly:

* `Ctx<TService>.Use(value)` calls
  `OverrideService<CtxValue<TService>>.Use(new CtxValue<TService>(value))`.

* `Ctx<TService>.Use(valueFactory)` calls
  `OverrideService<CtxValue<TService>>.Use(_ => new CtxValue<TService>(valueFactory()))`.

Using `CtxValue<TService>` separates **contextual values consumed via `Ctx<T>`** from
**standard DI service overrides registered via `OverrideService<T>.Register<TDefault>()`**,
and allows distinguishing "set to `null`" (`IsSet == true`, `Value == null`) from "never
set" (`_overrideFactoryAtCreation == null`).

### Snapshot at Construction & Accessor Semantics

When `new Ctx<TService>(ISysServiceProvider sp)` runs:

1. It captures
   `_overrideFactoryAtCreation = OverrideService<CtxValue<TService>>.CurrentFactory` at
   the moment the `Ctx<TService>` instance is constructed.

2. When a consumer reads one of its properties:

   * **`IsSet`:** Returns `_overrideFactoryAtCreation != null`.

   * **`ValueOrNull`:** If `_overrideFactoryAtCreation != null`, invokes
     `_overrideFactoryAtCreation(sp).Value` (memoized); otherwise throws
     `CtxNotAssignedException`.

   * **`Value`:** Evaluates `ValueOrNull` and throws `ArgumentNullException` if the result
     is `null`.

   * **`ValueOptional`:** Lazily invokes `_overrideFactoryAtCreation?.Invoke(sp).Value`
     (via `LazyGet<TService?>`) and returns `null` if no factory was present when
     `Ctx<TService>` was created.

## 6. Subtle Edge Cases & Why They Happen

1. **Resolving a service *before* `using (...)` and calling a method on it *inside* `using (...)`:**
   `Ctx<T>` captures `_overrideFactoryAtCreation` when `Ctx<T>` is constructed. If a
   parent service (and its injected `Ctx<T>`) was already built outside the `using`
   block, calling a method on that parent inside the `using` block uses the `Ctx<T>`
   snapshot from construction time. Always resolve the target service or factory *inside*
   the `using` block.

2. **Scoped or Singleton caching in MS.DI:**
   If a service is registered with `Scoped` lifetime and was already resolved once earlier
   in the same scope, MS.DI returns the cached instance from that scope's dictionary
   without invoking the registration factory again—even if a new
   `OverrideService<T>.Use(...)` scope is now active.

3. **Nested `Use(...)` scopes disposed out of order:**
   Each `Use(...)` returns a `Scope` holding the `previous` `Entry?` reference from when
   that push occurred. Disposing scopes in LIFO (`using`) order cleanly unwinds each
   frame back to its predecessor. Disposing scopes out of order would restore an earlier
   `previous` pointer, so always rely on standard `using` blocks.

4. **`UseIfNotOverridden` checks live state at call time:**
   `IsOverridden` checks whether `CurrentFactory` is currently non-null on the live
   `AmbientOverrideTracker` chain when `UseIfNotOverridden(...)` is called. If an override
   is already active on the current flow, it returns `NoOpScope.Instance` without
   pushing a new `Entry`.
