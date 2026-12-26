<script lang="ts">
	import { MousePointer2, Pointer, TextCursor } from '@lucide/svelte';
	import { cubicOut } from 'svelte/easing';
	import { Tween } from 'svelte/motion';

	const ROTATION_SPEED = 300;
	const ROTATION_MULTIPLIER = 2.5;
	const ROTATION_MIN = -25;
	const ROTATION_MAX = 50;

	let x = $state(0);
	let y = $state(0);
	let loaded = $state(false);
	let cursor = $state('auto'); // for example: pointer, text, default, none
	let color = 'black';

	let rotation = new Tween(0, {
		duration: ROTATION_SPEED,
		easing: cubicOut
	});

	$effect(() => {
		if (!loaded) return;

		document.documentElement.classList.add('custom-cursor'); // Add a "custom cursor added" thing to css
		return () => document.documentElement.classList.remove('custom-cursor'); // And remove on cleanup
	});

	const clamp = (value: number, min: number, max: number) => Math.min(Math.max(value, min), max);

	let timer: ReturnType<typeof setTimeout> | undefined;
	const handleMouseMoved = (e: MouseEvent) => {
		rotation.target = clamp((e.clientX - x) * ROTATION_MULTIPLIER, ROTATION_MIN, ROTATION_MAX);
		x = e.clientX;
		y = e.clientY;
		loaded = true;

		if (e.target instanceof Element) {
			cursor = getComputedStyle(e.target).cursor;
		}

		clearTimeout(timer);
		timer = setTimeout(() => {
			// Will only run if mouse movement stopped
			rotation.target = 0; // Reset mouse rotation
		}, 100);
	};
</script>

<svelte:window onmousemove={handleMouseMoved} />

{#if loaded}
	<div class="mouse-div" style:transform="translate({x}px, {y}px) rotate({rotation.current}deg)">
		{#if cursor == 'text'}
			<TextCursor {color} />
		{:else if (cursor = 'pointer')}
			<Pointer {color} />
		{:else}
			<MousePointer2 {color} />
		{/if}
	</div>
{/if}

<style>
	.mouse-div {
		pointer-events: none;
		position: fixed;
		top: 0;
		left: 0;
		z-index: 10;
	}

	:global(html.custom-cursor) {
		cursor: none;
	}
</style>
