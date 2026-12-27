<script lang="ts">
	import type { Snippet } from 'svelte';
	import type { MouseEventHandler } from 'svelte/elements';

	let {
		children,
		ariaLabel,
		class: className,
		type,
		onclick = $bindable()
	}: {
		children?: Snippet;
		ariaLabel?: string;
		class?: string;
		type?: 'button' | 'submit' | 'reset' | null;
		onclick?: MouseEventHandler<HTMLButtonElement> | null | undefined;
	} = $props();
</script>

<button class={['card', className]} aria-label={ariaLabel} {onclick} {type}>
	{#if children}
		{@render children()}
	{/if}
</button>

<style>
	button {
		transition: scale 0.6s cubic-bezier(0.34, 1.56, 0.64, 1);
		align-self: center;
	}

	button:hover {
		scale: 110%;
	}

	button:active {
		scale: 90%;
	}
</style>
