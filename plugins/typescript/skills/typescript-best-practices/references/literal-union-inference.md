# Literal Union Inference

Name a closed state set that survives beyond one local expression. Pass that name where an API would otherwise infer only the initial member.

```typescript
// BAD: Infer a State Setter From Only Its Initial Member
type RequestStatus = 'idle' | 'loading' | 'error';

const [state, setState] = useState('idle' as const);

setState('loading');
// Error: `'loading'` is not assignable to `'idle'`.
```

```typescript
// GOOD: Declare the Intended State Set at the Inference Boundary
type RequestStatus = 'idle' | 'loading' | 'error';

const [state, setState] = useState<RequestStatus>('idle');
setState('loading');
```

The explicit generic is necessary for a state that must represent more members than its initial value.

Use an explicit type when an API cannot infer its intended value shape.

```typescript
// `createContext` infers only null without the intended value type.
const Context = createContext<UserContextValue | null>(null);
```

Keep an ad-hoc conditional expression unannotated. TypeScript already infers its local literal union.

```typescript
const viewMode = isDetail ? 'detail' : 'list';
// Inferred: "detail" | "list"
```
