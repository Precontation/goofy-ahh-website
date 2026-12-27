<script lang="ts">
	import { ChevronDown, ChevronUp, RotateCcw } from '@lucide/svelte';
	import { prefersReducedMotion } from 'svelte/motion';

	let { value = $bindable(), wrap }: { value: number; wrap: boolean } = $props();
	let busy = $state(false);
	let busyIndex = $state(0);

	let card = $state<HTMLDivElement>();
	let reset = $state<HTMLSpanElement>();

	const tilt = (deg: number) => `perspective(600px) rotateX(${deg}deg)`;

	const incrementInput = async (positive: boolean = true) => {
		if (!card) return;
		const amount = positive ? 1 : -1;
		if (prefersReducedMotion.current) {
			if (wrap) value = (((value + amount) % 10) + 10) % 10;
			else value += amount;
			return;
		}

		busyIndex += 1;
		const myBusyIndex = busyIndex;
		busy = true;

		const out = card.animate(
			{ transform: [tilt(0), tilt(amount * 90)] },
			{ duration: 100, easing: 'linear', fill: 'forwards' }
		);
		await out.finished;

		if (wrap) value = (((value + amount) % 10) + 10) % 10;
		else value += amount;

		const back = card.animate(
			{ transform: [tilt(amount * -90), tilt(0)] },
			{ duration: 500, easing: 'cubic-bezier(0.34, 2, 0.64, 1)' }
		);
		out.cancel();
		await back.finished;

		if (busyIndex === myBusyIndex) busy = false;
	};
</script>

<div class={['code select-none', { busy }]}>
	<div class="flipper" bind:this={card} aria-hidden="true">
		<div class="face card flex flex-col">
			<div class="card selectable shadow-none">
				<ChevronUp strokeWidth="5" />
			</div>
			<div class="selectable grid place-items-center">
				<span class="digit col-start-1 row-start-1">
					{value}
				</span>
				<span class="reset col-start-1 row-start-1" bind:this={reset}>
					<RotateCcw strokeWidth="3" />
				</span>
			</div>
			<div class="card selectable shadow-none">
				<ChevronDown strokeWidth="5" />
			</div>
		</div>
	</div>
	<div class="hitbox">
		<button aria-label="Increment digit" onclick={() => incrementInput(true)}> </button>
		<button
			aria-label="Reset digit, currently {value}"
			onclick={() => {
				value = 0;
				reset?.animate(
					{ rotate: ['-25deg', '-360deg'] },
					{ duration: 500, easing: 'cubic-bezier(0.34, 1.4, 0.64, 1)' }
				);
			}}
		>
		</button>
		<button aria-label="Decrement digit" onclick={() => incrementInput(false)}> </button>
	</div>
</div>

<style>
	@reference '#layout.css';

	.face {
		font-size: larger;
		transition: transform 0.2s ease-out;
	}

	.flipper {
		pointer-events: none;
	}

	.code {
		position: relative;
	}

	.code:has(button:nth-child(2):is(:hover, :focus-visible)) .digit {
		visibility: hidden;
	}

	.code:nth-child(even) {
		z-index: 1;
	}

	@media (hover: hover) {
		.code:not(.busy):hover .face {
			transform: scale(103%);
		}

		.code:not(.busy):has(button:first-child:hover) .face {
			transform: perspective(600px) rotateX(10deg);
		}

		.code:not(.busy):has(button:last-child:hover) .face {
			transform: perspective(600px) rotateX(-10deg);
		}
	}

	.code:not(.busy):has(button:first-child:active) .face {
		transform: perspective(600px) rotateX(30deg);
		transition: transform 0.4s cubic-bezier(0.34, 2, 0.64, 1);
	}

	.code:not(.busy):has(button:last-child:active) .face {
		transform: perspective(600px) rotateX(-30deg);
		transition: transform 0.4s cubic-bezier(0.34, 2, 0.64, 1);
	}

	.face .selectable {
		aspect-ratio: 1/1;
		overflow: clip;
		place-content: center;
		background-color: transparent;
	}

	.reset {
		visibility: hidden;
		transition: rotate 0.1s ease-out;
	}

	.code:has(button:nth-child(2):is(:hover, :focus-visible)) .reset {
		visibility: visible;
	}

	.code:has(button:nth-child(2):active) .reset {
		rotate: -25deg;
	}

	.hitbox {
		position: absolute;
		flex-direction: column;
		inset: 0;
		display: flex;
	}

	.hitbox button {
		flex: 1;
	}

	@media (pointer: coarse) {
		.hitbox button:nth-child(2) {
			visibility: hidden;
		}
	}

	@variant max-md {
		.code {
			width: 3rem;
		}

		.face {
			padding: 0;
		}

		.face .selectable {
			display: grid;
			padding: 0;
		}
	}
</style>
