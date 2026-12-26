<script lang="ts">
	import favicon from '#lib/assets/favicon.svg';
	import CustomMouse from '#lib/components/ui/CustomMouse.svelte';
	import type { LayoutProps } from './$types';
	import './layout.css';

	let { children }: LayoutProps = $props();
</script>

<svelte:head>
	<link rel="icon" href={favicon} />
</svelte:head>

<CustomMouse />

<main>
	<div class="h-full">
		{@render children()}
	</div>
	<footer class="w-full text-center">
		© 2026 <a href="https://precontation.me" target="_blank" rel="noopener noreferrer">
			Precontation
		</a>
	</footer>
</main>
