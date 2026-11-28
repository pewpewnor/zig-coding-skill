---
name: zig-coding
description: Write or review Zig code for declaration order, naming, ownership, safety, concurrency, and error handling. Use for substantive Zig changes or reviews, not documentation-only work.
---

# Zig coding

## Layout and naming

- Use the pinned compiler's language and standard-library APIs and run `zig fmt` on changed sources.
- Use braces for statement control flow. Concise value-producing `if` and `switch` expressions are fine. Prefer guards over deeply nested branches.
- Separate function-body steps by purpose with blank lines; keep an acquisition beside its `defer` or `errdefer`.
- Use `snake_case` for values and fields, `camelCase` for functions, and `PascalCase` for types and type factories. Normalize acronyms: `GpuBuffer`, `readJson`, `EntityId`. Preserve external ABI spelling.
- Name file-as-struct files `PascalCase.zig`; other source files use `snake_case.zig`. Use `root.zig` for a directory's public module, using directories and subdirectories when they make responsibility and ownership easier to navigate. Do not impose a shallow layout or split code solely to create more folders.
- Keep human-facing messages and test descriptions lowercase; error tags remain `PascalCase`.
- Use `self` for receivers. Prefer meaningful names and distinguish IDs, indices, handles, counts, capacities and units.
- Do not add implementation comments to Zig source, except required license/generated notices. Put non-obvious contracts in separate API or architecture documentation.

## Imports and declaration order

Import a single used declaration directly. When using several declarations from the same module, import that module once and qualify references through its namespace. Do not repeat `@import` for individual aliases or add derived aliases just to shorten those references. For example, use `const database = @import("database/root.zig");` with `database.Database` and `database.errors`. Intentional public re-exports in module roots are allowed. Follow ZLS `source.organizeImports`: `std`, `builtin`/`root`, `build_options`, package imports, then file imports. Keep category spacing and do not group unrelated aliases together. Import sibling implementations directly rather than routing them through a facade. Follow package-specific namespace import rules when they override direct aliases;

Keep declarations private unless another module needs them. Use this order in namespace files, file-as-struct types and nested containers, skipping empty groups:

1. Imports, direct imported aliases and intentional re-exports.
2. Fields grouped by ownership and purpose; preserve enum/union tag order.
3. Public constants.
4. Public variables.
5. Public types without any method.
6. Public types with 1 or more method.
7. Public functions: lifecycle and primary operations first.
8. Private constants.
9. Private variables.
10. Private types without any method.
11. Private types with 1 or more method.
12. Private functions: grouped by responsibility and after callers where practical.
13. Standalone compile-time checks.
14. Tests.

`Self = @This()` belongs in private declarations. A computed type-factory call belongs with types, not import aliases. Separate groups, functions and multiline types with one blank line; adjacent simple constants may stay together.

Keep module roots thin and exports curated. Inspect functions around 60 lines and files around 400 lines for mixed responsibilities; refactor files at 500 nonblank, non-comment lines unless splitting would obscure ownership or create artificial fragments. Do not compress code to meet a count.

## Construction and ownership

- Use the constructor that states the input ownership contract: `initBorrowed(...)` retains caller-owned memory-backed resources; the caller keeps responsibility for releasing the originals, and they must outlive every borrow. `initOwned(...)` explicitly transfers responsibility for passed-in resources to the initialized object, whose `deinit()` releases them. Do not use `initOwn`, `fromOwnedSlice`, or plain `init` as alternative names for these contracts in project-owned APIs.
- Use `initCopy(...)` when constructing independent copies instead of retaining or taking ownership of the originals. State whether copied storage belongs to the object or to a caller-provided arena. Copying does not transfer ownership of the source.
- Reserve `init(...)` for value initialization and creation of internally owned resources without retaining caller-owned data payloads. Allocator and I/O interfaces are borrowed support dependencies; accepting them alone does not require an ownership suffix. Do not add both borrowed and owned variants unless the type actually supports both contracts. Use inferred construction such as `var value: Type = try .initBorrowed(...)` when supported; use literals for trivial non-owning structs.
- Prefer caller-provided storage for heap-backed fields when it fits the API. Pass `*std.heap.ArenaAllocator` when construction depends on arena lifetimes, rather than accepting an arbitrary allocator and silently assuming arena behavior. Borrowed resources are never freed by the borrower; internally allocated resources belong to their creating object unless an explicit arena or return contract assigns their lifetime to the caller.
- Use `const` unless mutable storage or reassignment is needed. Use `*const Self` for nonmutating methods and `*Self` for mutation.
- Never allocate or free the receiver itself inside struct lifecycle methods. Return `Self` from a constructor, or initialize caller-provided `*Self` storage when a stable address is required. The caller owns the struct storage and is responsible for freeing it if allocated; methods may allocate and release owned fields.
- Successful initialization establishes invariants; failed initialization releases internally owned partial resources. Ownership of passed-in resources transfers only on successful `initOwned()`; on failure the caller retains them. A borrowed arena may retain partial allocations until the caller resets or frees it; state this contract and do not reset unrelated caller allocations. Register cleanup immediately: `defer` for scope-owned resources, `errdefer` for ownership transferred on success.
- Give every allocation and native resource an owner and release point. Retain the selected allocator until allocations and deferred users are finished. Copying an owning value does not clone it.
- Specify owned versus borrowed returns and what invalidates borrows. Stable IDs do not imply stable addresses. Scratch allocations must not escape their reset boundary.
- Every struct `deinit()` must release owned resources and end cleanup with `self.* = undefined`, including wrappers and test fixtures. Save return values before invalidation and return them afterward. Destruction is not automatically idempotent.
- Prefer direct `deinit`, container cloning, or value copies. Use `deep.destroy` and `deep.clone` only when recursive ownership traversal is needed, such as nested owning lists; inline values need no recursive cleanup or cloning.
- Never read `undefined` storage before initialization. Localize unsafe casts and ABI adaptation behind explicit invariants.

## Safety and errors

Validate external data, recoverable stale handles, bounds and resource failures with runtime checks in every build. Use error unions for failures and optionals for expected absence. Declare named, explicit public error sets rather than exposing incidental inferred implementation errors; include application callback errors in a generic operation's declared contract. Propagate errors unless the current boundary can handle them meaningfully; do not silently swallow them.

Use assertions for programmer invariants, with no required side effects. Assertions do not replace runtime validation or synchronization. Keep expensive structural checks entirely inside `if (builtin.optimize == .debug)`; compile-time type/schema checks belong in explicit `comptime` evaluation. Do not disable safety to hide a failure or use `unreachable` for an inconvenient runtime case.

State failure guarantees precisely. Rejection, atomic publication and rollback are different contracts; test state preservation when promised. Check size arithmetic and bound externally driven allocation and queued work.

## Concurrency

Give mutable state a thread owner or explicit synchronization. Jobs receive disjoint writes or immutable reads, including reachable payloads and aliases. A const pointer, generation check or atomic reference count does not make its payload thread-safe.

Publish completed data through synchronized queues or launch/join boundaries. Define atomic ordering and lock order where used. Do not invoke callbacks or wait for dependent work while holding locks they may need. Cancellation is not completion: join workers and callbacks before freeing their storage. Keep allocator owners stable and respect allocator thread safety.

## Abstractions and verification

Prefer concrete types, composition and explicit dependencies. Explicitly type public parameters wherever practical; retain inferred generics for heterogeneous inputs when they make the API clearer. Prefer compile-time validation and configuration when they improve the contract, and runtime choices when they are more natural. Use generics where they express actual reuse; avoid reflection and type gymnastics that obscure navigation. Profile before introducing complex unsafe optimizations.

Verify changed behavior and meaningful failure paths with the owning package's actual checks. Test ownership cleanup and allocation failure where relevant. Public tests should exercise observable contracts without exposing private declarations for testing. Report checks actually run and distinguish cross-compilation from runtime validation.
