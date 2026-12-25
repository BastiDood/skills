# Predicate Validation

Parse, do not validate. A `.refine()` or `.superRefine()` predicate checks a value and then discards what it learned. The output type stays the same, so consumers must trust or repeat the check. Never use either method.

Use a built-in constraint when one expresses the rule.

```typescript
// BAD: The predicate repeats a built-in constraint.
const Password = z.string().refine(value => value.length >= 8, { error: 'Too short' });

// GOOD: The schema states the constraint.
const Password = z.string().min(8, { error: 'Too short' });
```

Otherwise, use a `.transform()` that reports its issues and returns the parsed value.

```typescript
// BAD: Consumers receive a string and must parse the URL again.
const Origin = z.string().refine(value => URL.canParse(value), { error: 'Invalid origin' });

// GOOD: Consumers receive the parsed URL.
const Origin = z.string().transform((value, context) => {
	const url = URL.parse(value);
	if (url !== null) return url;

	context.issues.push({ code: 'custom', message: 'Invalid origin', input: value });
	return z.NEVER;
});
```
