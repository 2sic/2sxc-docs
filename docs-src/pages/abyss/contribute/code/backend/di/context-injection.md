---
uid: Abyss.Contribute.Code.Backend.DI.ContextInjection
---

# Ambient Context Overrides (`Ctx<T>` & `OverrideService<T>`)

[!include["_contributors-only.md"](../../_contributors-only.md)]

## Why Standard DI Isn't Always Enough

Standard Dependency Injection (`Microsoft.Extensions.DependencyInjection`) is great when every
dependency is known upfront at registration time or when a service stays fixed for the
lifetime of a request or scope.

In real-world applications, however, you often run into situations where a service or piece
of context only becomes known **partway through an operation**—for example:

* **Context appears mid-flow:** A factory or coordinator loads a `Block` or `UserSession`
  halfway through processing and needs downstream services to use it without threading
  that parameter through five intermediate method calls and constructors.

* **Temporary behavior swaps:** A specific code path needs a different implementation of
  a service for a short block of work, then must immediately return to normal behavior
  afterward.

* **Cleaner tests:** A test wants to temporarily substitute an implementation or provide
  context data for a single scenario without rebuilding the entire DI container or
  mutating shared state.

Passing extra arguments through every method signature ("parameter drilling") clutters
code. Creating a brand-new DI scope or registering dozens of narrow sub-services for every
contextual variation adds ceremony and friction.

**Ambient context overrides** solve this by letting an outer caller temporarily set a
contextual value or override for the current execution flow (`using (...)`), while
downstream services receive it cleanly through constructor injection when resolved inside
that flow.

---

## How the Concept Works

Instead of hardcoding a single value at container build time, you separate **declaring a
need** from **supplying the value for a block of work**:

1. **Downstream code asks for `Ctx<T>` (or an overridable service):** A class takes
   `Ctx<IBlock>` in its constructor instead of requiring `IBlock` to be permanently
   registered in DI.

2. **An outer caller opens a `using` block:** Using `Ctx<IBlock>.Use(block)` (or
   `OverrideService<T>.Use(...)`), the caller attaches that value or implementation for the
   duration of the `using` block—including across `await` calls within that flow.

3. **Services are resolved inside the `using` block:** Resolving from the service provider
   *inside* the `using` block ensures the newly constructed service (and its `Ctx<T>` /
   overridden dependencies) sees the active override. Grabbing a service beforehand and
   calling it inside `using` is a common mistake because that service was already built in
   the outer context.

4. **Disposing the `using` block cleans up:** When execution leaves the `using` block, the
   override is automatically removed and earlier values (if nested) are restored.

### Mental Model: Scoped by Execution Flow, Not Just DI Lifetime

Think of `Ctx<T>` like a **temporary sign posted on a bulletin board for the current
task**:

* Anyone resolved inside that `using` block who asks for `Ctx<IBlock>` sees the block
  currently posted.
* If an inner `using` block posts a different `IBlock`, work resolved inside the inner
  block sees the new one, while work resolved in the outer block keeps the original.
* Once the `using` block ends, the sign comes down automatically.

---

## How to Use It

### 1. Supplying Context with `Ctx<T>.Use(...)`

Wrap the code that needs the context in a `using` statement, and **resolve the service
inside the `using` block** so its constructor dependencies pick up the override. You can
pass an existing instance or a factory function when you want creation delayed until
needed:

```csharp
using (Ctx<IBlock>.Use(block))
{
    var processor = serviceProvider.GetRequiredService<IBlockProcessor>();
    processor.Run();
}
// Outside the `using` block, the `IBlock` override is no longer active.
```

Using a factory function (`Func<T>`):

```csharp
var block = await BuildExpensiveContext(input);
using (Ctx<IBlock>.Use(block))
{
    var runner = serviceProvider.GetRequiredService<BlockRenderer>();
    await runner.Render();
}
```

### 2. Consuming Context via Constructor Injection

Inject `Ctx<T>` into any service that needs the contextual value:

```csharp
public sealed class BlockRenderer(Ctx<IBlock> blockCtx, IHtmlEncoder encoder)
{
    public string Render()
    {
        var block = blockCtx.Value;
        return encoder.Encode(block.Title);
    }
}
```

Notice that `IBlock` does **not** need a permanent registration in `IServiceCollection`
just to act as an ambient context value. And because `BlockRenderer` is resolved inside
the `using (Ctx<IBlock>.Use(block))` block, `blockCtx` captures `block` when
`BlockRenderer` is constructed.

### 3. Overriding Registered Services with `OverrideService<T>`

When you have a normal DI service with a default implementation and want to temporarily
swap its implementation or instance for a block of work, open the `using` block and
resolve the consumer or service inside it:

```csharp
// Swap to a specific implementation type for this block
using (OverrideService<INotificationSender>.Use<SilentNotificationSender>())
{
    var orderService = serviceProvider.GetRequiredService<IOrderService>();
    await orderService.CompleteOrderAsync(orderId);
}

// Or swap to a specific instance
using (OverrideService<IClock>.Use(fakeClock))
{
    var billingService = serviceProvider.GetRequiredService<IBillingService>();
    var invoice = billingService.CreateInvoice();
}
```

You can also guard an override so it only applies when nothing is already overriding `T`:

```csharp
using (OverrideService<IBlock>.UseIfNotOverridden(fallbackBlock))
{
    var processor = serviceProvider.GetRequiredService<IBlockProcessor>();
    processor.Run();
    // Uses `fallbackBlock` only if an outer caller hasn't already set an `IBlock` override.
}
```

---

## Reading Values from `Ctx<T>`

`Ctx<T>` gives you a few ways to read the value depending on whether the context is
mandatory, allowed to be `null`, or optional:

| Member          | When to Use It                                                                  | Behavior When Not Set                                                          |
| :-------------- | :------------------------------------------------------------------------------ | :----------------------------------------------------------------------------- |
| `IsSet`         | Checking beforehand whether an override was provided when `Ctx<T>` was created  | Returns `true` or `false` (never throws)                                       |
| `Value`         | The context **must** exist and must not be `null`                               | Throws `CtxNotAssignedException` (or `ArgumentNullException` if set to `null`) |
| `ValueOrNull`   | The context **must** have been set via `.Use(...)`, but `null` is a valid value | Throws `CtxNotAssignedException` if not set; returns `T?` otherwise            |
| `ValueOptional` | The context is **optional**—code can run whether or not `.Use(...)` was called  | Returns `null` without throwing                                                |

### Example: Optional vs. Required Context

```csharp
public sealed class AuditLogger(Ctx<IUserSession> sessionCtx)
{
    public void LogAction(string action)
    {
        // Safe to call even outside a `Ctx<IUserSession>.Use(...)` block
        var userId = sessionCtx.ValueOptional?.UserId ?? "anonymous";
        WriteLog(userId, action);
    }
}
```

When resolved inside `using (Ctx<IUserSession>.Use(currentSession))`,
`serviceProvider.GetRequiredService<AuditLogger>()` gets a `sessionCtx` containing
`currentSession`. When resolved outside any `Use(...)` block, `sessionCtx.ValueOptional` is
`null` and logs `"anonymous"`.

---

## Common Patterns & Good Practices

* **Resolve inside the `using` block:** Always resolve the service (or factory/child
  scope) *inside* the `using` block rather than reusing a service instance created before
  `using` started.

* **Keep `using` scopes small and explicit:** Wrap the specific call or workflow that
  needs the override rather than opening a wide block around unrelated work.
  
* **Prefer `ValueOptional` for cross-cutting helpers:** Shared utilities (like logging,
  telemetry, or diagnostics) that sometimes run outside a context block should read
  `ValueOptional` rather than crashing when no context was set.

* **Use `Value` at boundaries that require context:** If a component genuinely cannot do
  its job without `Ctx<IBlock>`, reading `.Value` fails fast with a clear
  `CtxNotAssignedException` instead of silently misbehaving later.

* **Add a `hint` when debugging complex flows:** If your
  `OverrideService<T>.Use(...)` calls support an optional hint or caller name, use short,
  descriptive hints when nesting multiple overrides so diagnostic paths are easy to read.

---

## Limitations & Gotchas to Keep in Mind

1. **Snapshot timing on `Ctx<T>` (and pre-resolved services):** `Ctx<T>` captures the
   active override at the moment the `Ctx<T>` instance itself is constructed. If you
   create a service or `Ctx<T>` *outside* a `using` block and only call a method on it
   *inside* a `using` block, it still holds the injection context from before the `using`
   block. Always resolve from the service provider inside the `using` block when setting
   up contextual work.

2. **Already-resolved `Scoped` or `Singleton` services:** If a normal DI service is
   registered as `Scoped` and has **already** been resolved earlier in the same scope
   before your `using` block, DI will return the already-cached instance for that scope
   rather than re-running creation logic inside the `using` block.

3. **Async boundaries:** Overrides flow across normal `async` / `await` continuations
   within the same logical execution flow, but background work kicked off outside that
   flow or on detached threads won't automatically inherit overrides unless explicitly
   captured or passed along.

4. **Not a replacement for explicit domain parameters:** Ambient overrides shine for
   cross-cutting context and temporary swaps. If a value is a core, permanent input to a
   method or domain object (for example, `CalculateTotal(Order order)`), pass it explicitly
   so the signature stays honest and easy to read.

## History

* Context Injection introduced in v22.02 2026-11-25
