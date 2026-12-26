<script lang="ts">
	import type { Snippet } from 'svelte';

	let {
		title,
		description,
		children
	}: { title?: string; description?: string; children?: Snippet } = $props();
</script>

<div class="card flex flex-col gap-5 p-10">
	<div>
		<h2>{title}</h2>
		<p class="text-muted">{description}</p>
	</div>
	{#if children}
		{@render children()}
	{/if}
</div>
