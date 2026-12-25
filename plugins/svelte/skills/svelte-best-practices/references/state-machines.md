# State Machines

Model a finite UI flow as one discriminated state machine.

Keep the status union and its state contracts in a TypeScript module. A Svelte component imports the finished finite-state contract.

```typescript
// lobby-state.ts
// GOOD: one discriminant determines every valid state.
export type LobbyStatus = 'idle' | 'joining' | 'active' | 'failed';

interface IdleLobby {
	status: 'idle';
}

interface JoiningLobby {
	status: 'joining';
}

interface ActiveLobby {
	status: 'active';
	lobbyId: string;
}

interface FailedLobby {
	status: 'failed';
	message: string;
}

export type LobbyState = IdleLobby | JoiningLobby | ActiveLobby | FailedLobby;

export function getLobbyLabel(state: LobbyState) {
	switch (state.status) {
		case 'idle':
			return 'Ready to join';
		case 'joining':
			return 'Joining';
		case 'active':
			return `Connected to ${state.lobbyId}`;
		case 'failed':
			return state.message;
	}
}
```

```svelte
<!-- GOOD: Import the Finished State Contract -->

<!-- Lobby.svelte -->
<script lang="ts">
	import type { LobbyState } from './lobby-state';

	let lobby = $state<LobbyState>({ status: 'idle' });
</script>
```
