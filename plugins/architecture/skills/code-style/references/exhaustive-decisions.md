# Exhaustive Decisions

Handle every member of a finite state space. Make a new member a type-checking failure instead of letting it fall through to an unrelated default.

```typescript
type Status = 'active' | 'paused' | 'stopped';

// BAD: every non-active state inherits gray.
function statusColorWithFallback(status: Status) {
	if (status === 'active') return 'green';
	return 'gray';
}

// GOOD: each state has an explicit case.
function statusColor(status: Status) {
	switch (status) {
		case 'active':
			return 'green';
		case 'paused':
			return 'yellow';
		case 'stopped':
			return 'gray';
	}
}
```

Enforce completeness with the target language's exhaustive type checker or linter. Keep closed decisions limited to real cases instead of adding synthetic unreachable branches or assertion helpers. Validate external values at their input boundary.

Reserve a default branch for an open domain, such as an arbitrary string or number, where the remaining values share one defined behavior.
