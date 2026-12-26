<script lang="ts">
	import { ChevronDown, ChevronUp, RotateCcw } from '@lucide/svelte';

	let { value = $bindable(), wrap }: { value: number; wrap: boolean } = $props();
	let busy = $state(false);
	let card = $state<HTMLDivElement>();

	const tilt = (deg: number) => `perspective(600px) rotateX(${deg}deg)`;

	const incrementInput = async (positive: boolean = true) => {
		if (!card) return;
		busy = true;

		const out = card.animate(
			{ transform: [tilt(positive ? 30 : -30), tilt(positive ? 90 : -90)] },
			{ duration: 100, easing: 'linear', fill: 'forwards' }
		);
		await out.finished;

		const amount = positive ? 1 : -1;
		value = (((value + amount) % 10) + 10) % 10;

		const back = card.animate(
			{ transform: [tilt(positive ? -90 : 90), tilt(0)] },
			{ duration: 500, easing: 'cubic-bezier(0.34, 2, 0.64, 1)' }
		);
		out.cancel();
		await back.finished;

		busy = false;
	};
</script>

<div class={['card code flex flex-col', busy && 'busy']} bind:this={card}>
	<button
		class="card shadow-none"
		aria-label="Increment digit"
		onclick={() => incrementInput(true)}
	>
		<ChevronUp strokeWidth="5" />
	</button>
	<button
		class="group reset grid place-items-center"
		aria-label="Reset digit, currently {value}"
		onclick={(e) => {
			value = 0;
			e.currentTarget.lastElementChild?.animate(
				{ rotate: ['-25deg', '-360deg'] },
				{ duration: 500, easing: 'cubic-bezier(0.34, 1.4, 0.64, 1)' }
			);
		}}
	>
		<span class="col-start-1 row-start-1 group-hover:invisible group-focus-visible:invisible">
			{value}
		</span>
		<RotateCcw
			strokeWidth="3"
			class="invisible col-start-1 row-start-1 group-hover:visible group-focus-visible:visible"
		/>
	</button>
	<button
		class="card shadow-none"
		aria-label="Decrement digit"
		onclick={() => incrementInput(false)}
	>
		<ChevronDown strokeWidth="5" />
	</button>
</div>

<style>
	.code {
		font-size: larger;
		text-align: center;
		transition: transform 0.1s ease-out;
	}

	.card.code:hover {
		transform: scale(103%);
	}

	.card.code:nth-child(even) {
		z-index: 1;
	}

	.card.code:not(.busy):has(button:first-child:hover) {
		transform: perspective(600px) rotateX(10deg);
	}

	.card.code:not(.busy):has(button:last-child:hover) {
		transform: perspective(600px) rotateX(-10deg);
	}

	.card.code:not(.busy):has(button:first-child:active) {
		transform: perspective(600px) rotateX(30deg);
	}

	.card.code:not(.busy):has(button:last-child:active) {
		transform: perspective(600px) rotateX(-30deg);
	}

	.code button {
		aspect-ratio: 1/1;
		overflow: clip;
		place-content: center;
		background-color: transparent;
	}

	.reset {
		transition: rotate 0.1s ease-out;
	}

	.reset:active {
		rotate: -25deg;
	}
</style>
