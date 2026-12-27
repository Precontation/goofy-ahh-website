<script lang="ts">
	import { circOut } from 'svelte/easing';
	import { draw, fade } from 'svelte/transition';

	let {
		name,
		checked = $bindable(),
		onDisappear,
		onChanged
	}: {
		name: string;
		checked: boolean;
		onDisappear?: () => void;
		onChanged?: () => void;
	} = $props();
	let disappearTimeout: number;

	const handleClick = () => {
		checked = !checked;
		if (onChanged) onChanged();

		if (!onDisappear) return;
		if (!checked) {
			clearTimeout(disappearTimeout);
			return;
		}
		disappearTimeout = setTimeout(() => {
			onDisappear();
		}, 700);
	};
</script>

<button aria-checked={checked} role="checkbox" onclick={handleClick}>
	<svg viewBox="0 0 24 24" aria-hidden="true">
		<rect x="3" y="3" width="18" height="18" rx="5" class={['box', { checked }]} />

		{#if checked}
			<g out:fade>
				<path
					transition:draw={{ duration: 500, easing: circOut }}
					d="M7 12.5l3 3 13-13"
					class="check"
				/>
			</g>
		{/if}
	</svg>

	<span>{name}</span>
</button>

<style>
	button {
		font-size: xx-large;
		display: flex;
		gap: 0.5rem;
		font-size: medium;
	}

	svg {
		overflow: visible;
		width: 24px;
		height: 24px;
		fill: none;
		stroke-width: 2.5;
		stroke-linecap: round;
		stroke-linejoin: round;
	}

	.box {
		stroke: currentColor;
		transition:
			fill 0.5s ease,
			stroke 0.5s ease;
	}

	/* .box.checked {
		fill: black;
		stroke: black;
	} */

	.check {
		stroke: black;
		stroke-width: 5;
	}
</style>
