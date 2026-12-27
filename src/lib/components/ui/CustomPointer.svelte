<script lang="ts">
	import { MousePointer2, Pointer, TextCursor } from '@lucide/svelte';
	import { cubicOut } from 'svelte/easing';
	import { Tween } from 'svelte/motion';

	const ROTATION_SPEED = 300;
	const ROTATION_MULTIPLIER = 2.5;
	const ROTATION_MIN = -25;
	const ROTATION_MAX = 50;

	const MOUSE_DOWN_SCALE_SPEED = 300;
	const MOUSE_DOWN_SCALE_MODIFIER = 0.9;

	let x = $state(0);
	let y = $state(0);
	let shown = $state(false);
	let cursor = $state('auto'); // for example: pointer, text, default, none
	let dragging = false;
	let color = 'black';
	let fill = 'white';
	let hoverElement: Element | undefined;

	let rotation = new Tween(0, {
		duration: ROTATION_SPEED,
		easing: cubicOut
	});

	let scale = new Tween(1, {
		duration: MOUSE_DOWN_SCALE_SPEED,
		easing: cubicOut
	});

	$effect(() => {
		if (!shown) return;

		document.documentElement.classList.add('custom-cursor'); // Add a "custom cursor added" thing to css
		return () => document.documentElement.classList.remove('custom-cursor'); // And remove on cleanup
	});

	const clamp = (value: number, min: number, max: number) => Math.min(Math.max(value, min), max);

	let timer: ReturnType<typeof setTimeout> | undefined;
	const handleMouseMoved = (e: PointerEvent) => {
		if (e.pointerType !== 'mouse') return;
		if (dragging) return;

		if (shown)
			rotation.target = clamp((e.clientX - x) * ROTATION_MULTIPLIER, ROTATION_MIN, ROTATION_MAX);
		x = e.clientX;
		y = e.clientY;
		shown = true;

		if (e.target instanceof Element && e.target !== hoverElement) {
			hoverElement = e.target;
			const html = document.documentElement;
			html.classList.remove('custom-cursor');
			cursor = getComputedStyle(e.target).cursor;
			console.log(e.target);
			html.classList.add('custom-cursor');
		}

		clearTimeout(timer);
		timer = setTimeout(() => {
			// Will only run if mouse movement stopped
			rotation.target = 0; // Reset mouse rotation
		}, 100);
	};
</script>

<svelte:document
	onpointerover={(e) => {
		if (!e || !e.target) return;
		if (e.target instanceof HTMLIFrameElement) shown = false;
	}}
/>

<svelte:window
	onpointermove={handleMouseMoved}
	ondragstart={() => {
		dragging = true;
		shown = false;
		scale.target = 1;
	}}
	ondragend={() => {
		dragging = false;
	}}
	onpointerdown={(e) => {
		if (e.pointerType !== 'mouse') return;
		scale.target = MOUSE_DOWN_SCALE_MODIFIER;
		dragging = false;
	}}
	onpointerup={() => {
		scale.target = 1;
	}}
/>
<svelte:body onpointerleave={() => (shown = false)} />

<div
	class={['mouse-div [view-transition-name:cursor]', !shown && 'opacity-0']}
	style:transform="translate({x}px, {y}px) rotate({rotation.current}deg) scale({scale.current *
		100}%)"
>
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

<style>
	.mouse-div {
		transform-origin: top left;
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
