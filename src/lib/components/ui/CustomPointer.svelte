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
	let fill = 'white';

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
		if (loaded)
			rotation.target = clamp((e.clientX - x) * ROTATION_MULTIPLIER, ROTATION_MIN, ROTATION_MAX);
		x = e.clientX;
		y = e.clientY;
		loaded = true;

		if (e.target instanceof Element) {
			const html = document.documentElement;
			html.classList.remove('custom-cursor');
			cursor = getComputedStyle(e.target).cursor;
			html.classList.add('custom-cursor');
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
		{#if cursor === 'text'}
			<TextCursor class="-translate-x-3 -translate-y-3" {color} />
		{:else if cursor === 'pointer'}
			<Pointer
				class="-translate-x-2"
				{color}
				{fill}
				style="background: linear-gradient({fill}, {fill}) 6px 10px / 12px 5px no-repeat"
			/>
		{:else}
			<MousePointer2 {color} {fill} />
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

	:global(html.custom-cursor),
	:global(html.custom-cursor *) {
		cursor: none !important;
	}
</style>
