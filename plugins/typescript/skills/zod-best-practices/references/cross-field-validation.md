# Cross-Field Validation

Use one `.transform()` when a rule relates several fields. Push each issue at its field, then return only what consumers need.

```typescript
// BAD: Collapse Several Relationship Failures Into One Root Issue
const AccountChange = z
	.object({
		email: z.email(),
		emailConfirmation: z.email(),
		password: z.string().min(12),
		passwordConfirmation: z.string(),
	})
	.refine(
		value =>
			value.email === value.emailConfirmation && value.password === value.passwordConfirmation,
		{ message: 'Confirm the email and password' },
	);
```

With one issue from one `.refine()` predicate, the form cannot tell which confirmations failed when both are wrong.

```typescript
// GOOD: Report Each Relationship Failure at Its Field
const AccountChange = z
	.object({
		email: z.email(),
		emailConfirmation: z.email(),
		password: z.string().min(12),
		passwordConfirmation: z.string(),
	})
	.transform((value, context) => {
		const { email, emailConfirmation, password, passwordConfirmation } = value;
		if (email !== emailConfirmation) {
			context.issues.push({
				code: 'custom',
				message: 'Emails must match',
				path: ['emailConfirmation'],
				input: emailConfirmation,
			});
		}

		if (password !== passwordConfirmation) {
			context.issues.push({
				code: 'custom',
				message: 'Passwords must match',
				path: ['passwordConfirmation'],
				input: passwordConfirmation,
			});
		}

		return { email, password };
	});
```

The output drops both confirmation fields because their only purpose ends once they match. Pushing an issue fails the parse, so consumers never receive the returned object when a confirmation is wrong.
