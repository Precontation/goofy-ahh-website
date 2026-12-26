<script lang="ts">
	import favicon from '#lib/assets/favicon.svg';
	import CustomMouse from '#lib/components/ui/CustomPointer.svelte';
	import type { LayoutProps } from './$types';
	import './layout.css';

	let { children }: LayoutProps = $props();
</script>

<svelte:head>
	<link rel="icon" href={favicon} />
</svelte:head>

<CustomMouse />

<div class="page card overflow-clip">
	<main class="h-full">
		{@render children()}
	</main>
	<footer class="w-full text-center">
		<span>© 2026</span>
		<a href="https://precontation.me" target="_blank" rel="noopener noreferrer"> Precontation </a>
	</footer>
</div>
