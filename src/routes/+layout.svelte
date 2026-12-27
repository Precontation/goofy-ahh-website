<script lang="ts">
	import favicon from '#lib/assets/favicon.svg';
	import Background from '#lib/components/Background/Background.svelte';
	import CustomPointer from '#lib/components/ui/CustomPointer.svelte';
	import { onNavigate } from '$app/navigation';
	import { resolve } from '$app/paths';
	import type { LayoutProps } from './$types';
	import './layout.css';

	let { children }: LayoutProps = $props();

	onNavigate((navigation) => {
		if (!document.startViewTransition) return;

		return new Promise((resolve) => {
			document.startViewTransition(async () => {
				resolve();
				await navigation.complete;
			});
		});
	});
</script>

<svelte:head>
	<link rel="icon" href={favicon} />
</svelte:head>

<Background />
<CustomPointer />

<div class="page card [view-transition-name:background-card]">
	<main class="h-full">
		{@render children()}
	</main>
</div>

<footer class="mt-auto w-full text-center">
	<span>© 2026</span>
	<a href="https://precontation.me" target="_blank" rel="noopener noreferrer"> Precontation </a>
	<span>•</span>
	<a href={resolve('about')}>About this Website</a>
</footer>
