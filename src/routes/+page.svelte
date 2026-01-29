<script lang="ts">
	import init, { greet } from '../../rustlib/pkg';
</script>

<h1>Welcome to SvelteKit</h1>

<div>Is Rust ans WASM working?</div>

{#await init()}
	<p>Loading...</p>
{:then}
	<p>{greet('Wayne')}</p>
{:catch error}
	<p>Error: {error.message}</p>
{/await}
