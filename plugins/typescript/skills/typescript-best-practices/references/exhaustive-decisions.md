# Exhaustive Decisions

Use a `switch` when every member of a closed value set or structured union has distinct behavior. Do not add synthetic `default` branches, `never` annotations, `satisfies never`, or assertion helpers to prove a closed switch exhaustive.

```typescript
// BAD: Hide Missing Members Behind a Default
type Status = 'success' | 'failed' | 'pending';

function getStatusColor(status: Status) {
	switch (status) {
		case 'success':
			return 'green';
		case 'failed':
			return 'red';
		default:
			return 'gray';
	}
}
```

The fallback silently accepts `'pending'` and any future member.

```typescript
// GOOD: Handle Each Member Explicitly
type Status = 'success' | 'failed' | 'pending';

function getStatusColor(status: Status) {
	switch (status) {
		case 'success':
			return 'green';
		case 'failed':
			return 'red';
		case 'pending':
			return 'yellow';
	}
}
```

An exhaustive `switch` needs no `default`. TypeScript already treats the end of the `switch` as unreachable. A `default` that returns, throws, or logs is dead code.

Add a `default` only when the switched type is open, such as `string` or `number`, and the remaining values share one defined behavior.

Use a `switch` to look up one value. Use `satisfies Record<Member, Value>` only when a consumer takes the whole object and it needs one value for every member of a closed set.

```typescript
const statusColors = {
	success: 'green',
	failed: 'red',
	pending: 'yellow',
} satisfies Record<Status, string>;
```
