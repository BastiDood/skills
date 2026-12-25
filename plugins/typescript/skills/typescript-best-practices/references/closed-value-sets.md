# Closed Value Sets

Give a named, closed set of primitive values one declaration. Choose the form from how the values read at their call sites.

- **Self-describing strings:** declare a union of string literals. The compiler still rejects unknown members.
- **Opaque numeric codes:** declare one constant per code and a union of their types when an external protocol owns codes such as `11`. The constant names carry the meaning.
- **Bit flags:** declare one integer constant per flag. A bitfield can hold several flags at once, so its type is `number` instead of a union.

```typescript
// GOOD: each value explains itself.
export type RequestStatus = 'idle' | 'loading' | 'success' | 'failed';

// GOOD: the protocol's codes need names.
export const CHANNEL_GUILD_TEXT = 0;
export const CHANNEL_PUBLIC_THREAD = 11;
export type ChannelType = typeof CHANNEL_GUILD_TEXT | typeof CHANNEL_PUBLIC_THREAD;

// GOOD: flags combine, so callers accept `number`.
export const EPHEMERAL = 64;
export const SUPPRESS_NOTIFICATIONS = 4096;
```

Do not declare an `enum`. It compiles to a runtime object that bundlers do not remove member by member, and tools that only strip types reject it. A `const enum` has the same cost under `isolatedModules`, which `verbatimModuleSyntax` implies, because its members are not inlined across files. Bundlers can inline scalar constants and remove the unused ones.
