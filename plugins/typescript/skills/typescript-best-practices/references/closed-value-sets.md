# Closed Value Sets

Give a named, closed set of primitive values one declaration. Choose the form from how the values read at their call sites.

- **Self-describing strings:** declare a union of string literals. Types leave no runtime object, and the compiler still rejects unknown members.
- **Opaque numeric codes:** declare a plain `enum` with explicit values when an external protocol owns codes such as `11`. The member names carry the meaning.
- **Bit flags:** declare one integer constant per flag. A bitfield can hold several flags at once, so an `enum` describes it incorrectly.

```typescript
// GOOD: each value explains itself.
export type RequestStatus = 'idle' | 'loading' | 'success' | 'failed';

// GOOD: the protocol's codes need names.
export enum ChannelType {
	GuildText = 0,
	PublicThread = 11,
}

// GOOD: flags combine, so callers accept `number`.
export const EPHEMERAL = 64;
export const SUPPRESS_NOTIFICATIONS = 4096;
```

Do not declare a `const enum`. Under `isolatedModules`, which `verbatimModuleSyntax` implies, it compiles to the same runtime object as a plain `enum` and is not inlined across files.
