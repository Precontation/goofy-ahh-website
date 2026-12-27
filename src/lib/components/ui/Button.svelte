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

<div class="wrapper">
	<div class={['button-face card', className]}>
		{#if children}
			{@render children()}
		{/if}
	</div>
	<button class="hitbox" aria-label={ariaLabel} {onclick} {type}> </button>
</div>

<style>
	@reference '#layout.css';

	.wrapper {
		position: relative;
		display: inline-grid;
		align-self: center;
		border-radius: var(--radius-round);
	}

	.button-face {
		transition: scale 0.6s cubic-bezier(0.34, 1.56, 0.64, 1);
		overflow: clip;
	}

	.hitbox {
		position: absolute;
		inset: 0;
		border-radius: var(--radius-round);
		opacity: 0;
		/* background-color: red; */
	}

	.wrapper:has(.hitbox:hover) .button-face {
		scale: 110%;
	}

	.wrapper:has(.hitbox:active) .button-face {
		scale: 90%;
	}

	@variant max-md {
		.button-face {
			padding: 1rem;
		}
	}
</style>
