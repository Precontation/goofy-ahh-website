<script lang="ts">
	import Digit from './Digit.svelte';

	let { answer, wrap = true }: { answer: number; wrap?: boolean } = $props();

	// TODO: not ignore
	// svelte-ignore state_referenced_locally
	let input: Array<number> = $state(new Array(answer.toString().length).fill(0));
</script>

<div class="card flex w-fit self-center overflow-visible p-2">
	{#each answer.toString() as _, i}
		<Digit value={input[i]} {wrap} />
	{/each}
</div>
