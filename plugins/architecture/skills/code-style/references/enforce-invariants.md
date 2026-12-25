# Enforce Invariants

Choose representations that exclude invalid combinations. Do not represent one domain state with independent flags or optional fields that can contradict each other.

```typescript
// BAD: contradictory combinations are representable.
interface RequestFlags<Data> {
	isLoading: boolean;
	data?: Data;
	error?: Error;
}

// GOOD: each state has one valid shape.
type RequestStatus = 'idle' | 'loading' | 'success' | 'failure';

interface IdleState {
	status: 'idle';
}
interface LoadingState {
	status: 'loading';
}
interface SuccessState<Data> {
	status: 'success';
	data: Data;
}
interface FailureState {
	status: 'failure';
	error: Error;
}

type RequestState<Data> = IdleState | LoadingState | SuccessState<Data> | FailureState;
```

If the representation can exclude an invalid state, redesign the representation. Otherwise, validate the invariant at the boundary and fail explicitly when it is violated.

Do not add fallback values to make an invalid combination executable. Validate external values before they enter the representation. After construction, internal code can rely on the invariant.
