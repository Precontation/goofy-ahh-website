<script lang="ts">
	import type { Snippet } from 'svelte';

	let {
		title,
		description,
		activeCard = false,
		children
	}: { title?: string; description?: string; activeCard?: boolean; children?: Snippet } = $props();
</script>

<div class={['card flex flex-col gap-5 p-10', activeCard && '[view-transition-name:active-card]']}>
	<div>
		<h2>{title}</h2>
		<p class="italic">{description}</p>
	</div>
	{#if children}
		{@render children()}
	{/if}
</div>
