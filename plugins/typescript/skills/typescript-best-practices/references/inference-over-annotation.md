# Inference Over Annotation

Infer locals and returns whenever TypeScript proves the intended contract. Add type information where inference cannot establish a required contract, or to establish an empty collection's contract at construction.

```typescript
// BAD: the valued async return is already inferred.
async function readAnnotatedPort(path: string): Promise<number> {
	return Number(await readFile(path, 'utf8'));
}

// GOOD: infer valued, valueless, sync, and async returns.
// Keep parameter contracts when context or an initializer cannot supply them.
async function readPort(path: string) {
	return Number(await readFile(path, 'utf8'));
}

// GOOD: a binding without an initializer states the type that every branch must assign.
function describeRole(isOwner: boolean) {
	let label: string;
	let color: string;
	if (isOwner) {
		label = 'Owner';
		color = 'gold';
	} else {
		label = 'Member';
		color = 'gray';
	}
	return { label, color };
}
```

```typescript
interface User {
	name: string;
}

// GOOD: a throwing declaration can infer `void`. `never` states that it cannot return.
function fail(message: string): never {
	throw new Error(message);
}

// GOOD: a parser returns the type that it proved.
// Do not write `is` or `asserts` signatures. TypeScript does not check that the body proves them.
function parseUser(value: unknown) {
	return v.parse(UserSchema, value);
}

interface Loading {
	status: 'loading';
}

interface Loaded {
	status: 'loaded';
	value: string;
}

type LoadState = Loading | Loaded;

// GOOD: the owner's intentional return contract constrains every branch.
function createLoadState(value?: string): LoadState {
	return typeof value === 'undefined' ? { status: 'loading' } : { status: 'loaded', value };
}

// GOOD: `satisfies` checks this value while retaining its narrower inferred type.
function createLoadedState(value: string) {
	return { status: 'loaded', value } satisfies LoadState;
}
```

Give empty collections explicit element, key, and value contracts. Use an element annotation with an array literal and constructor generics for `Map` and `Set`. Do not rely on later insertions to evolve their types. Infer populated collections when their initial values establish the intended contract.

```typescript
// GOOD: the empty array's element contract constrains every later insertion.
const users: User[] = [];

// GOOD: constructor generics establish both key and value contracts.
const usersById = new Map<string, User>();
```

## Inferred Filter Predicates

In TypeScript 5.5 and later, let supported filter callbacks infer their predicates from the boolean expression.

```typescript
const values = ['Ada', 0, '', 42];

// BAD: the explicit predicate repeats inference and can assert an incorrect result.
const assertedNames = values.filter((value): value is string => typeof value === 'string');

// GOOD: the callback infers `string[]`. Retain `filter` instead of substituting `flatMap`.
const names = values.filter(value => typeof value === 'string');

const candidates = [
	{ active: true, visible: false },
	{ active: true, visible: true },
];

// GOOD: pure conditions share one pass when behavior and narrowing are preserved.
// Keep stages separate if combining them changes effects or callback index/array inputs.
const visibleUsers = candidates.filter(({ active, visible }) => active && visible);
```

Check the resulting type: compound or truthiness expressions do not always narrow. Preserve valid zero and empty values.

## Defining-Module Result Contracts

The defining module owns its named result contract. Do not derive `ReturnType` or `Awaited<ReturnType<...>>` from an imported function in a consumer.

```typescript
// reports.ts

// Export a contract only when consumers need it. Reuse an existing domain/schema
// type or an owner-local alias. No return annotation or forwarding wrapper is needed.
export type Summary = ReturnType<typeof summarize>;
// Ordinary call results stay inferred in the defining module.
export function summarize(rows: readonly number[]) {
	return { count: rows.length, total: rows.reduce((sum, value) => sum + value, 0) };
}
```

```typescript
// BAD: the consumer derives a contract owned by `reports.ts`.
import { summarize } from './reports';
type Summary = ReturnType<typeof summarize>;
```

```typescript
// GOOD: the consumer imports the owner's named contract.
import type { Summary } from './reports';

function renderSummary(summary: Summary) {
	return summary.total.toFixed(2);
}
```
