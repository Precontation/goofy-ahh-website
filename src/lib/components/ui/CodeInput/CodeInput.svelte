<script lang="ts">
	import { ChevronDown, ChevronUp, RotateCcw } from '@lucide/svelte';

	let { answer }: { answer: number } = $props();
	const BACK_OUT_EASING = 'cubic-bezier(0.34, 1.4, 0.64, 1)';

	// TODO: not ignore
	// svelte-ignore state_referenced_locally
	let input: Array<number> = $state(new Array(answer.toString().length).fill(0));

	// svelte-ignore state_referenced_locally
	let inputsBusy: Array<boolean> = $state(new Array(answer.toString().length).fill(false));

	const setInputValue = (index: number, amount: number) => {
		if (inputsBusy[index]) return;
		input[index] = amount;
	};

	const tilt = (deg: number) => `perspective(600px) rotateX(${deg}deg)`;

	const incrementInput = async (
		e: MouseEvent & { currentTarget: HTMLElement },
		index: number,
		positive: boolean = true
	) => {
		if (inputsBusy[index]) return;

		const card = e.currentTarget.parentElement;
		if (!card) return;

		inputsBusy[index] = true;

		const out = card.animate(
			{ transform: [tilt(positive ? 30 : -30), tilt(positive ? 89 : -89)] },
			{ duration: 100, easing: 'linear', fill: 'forwards' }
		);
		await out.finished;

		input[index] += positive ? 1 : -1;

		const back = card.animate(
			{ transform: [tilt(positive ? -89 : 89), tilt(0)] },
			{ duration: 100, easing: 'ease-out' }
		);
		out.cancel();
		await back.finished;

		inputsBusy[index] = false;
	};
</script>

<div class="card flex w-fit overflow-visible p-2">
	{#each answer.toString() as _, i}
		<div class="card code flex flex-col" style="z-index: {i % 2};">
			<button class="card shadow-none" onclick={(e) => incrementInput(e, i, true)}>
				<ChevronUp strokeWidth="5" />
			</button>
			<button
				class="group reset grid place-items-center"
				aria-label="Reset digit, currently {input[i]}"
				onclick={(e) => {
					setInputValue(i, 0);
					e.currentTarget.lastElementChild?.animate(
						{ rotate: ['-25deg', '-360deg'] },
						{ duration: 500, easing: BACK_OUT_EASING }
					);
				}}
			>
				<span class="col-start-1 row-start-1 group-hover:invisible group-focus-visible:invisible">
					{input[i]}
				</span>
				<RotateCcw
					strokeWidth="3"
					class="invisible col-start-1 row-start-1 group-hover:visible group-focus-visible:visible"
				/>
			</button>
			<button class="card shadow-none" onclick={(e) => incrementInput(e, i, false)}>
				<ChevronDown strokeWidth="5" />
			</button>
		</div>
	{/each}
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

	.card.code:has(button:first-child:hover) {
		transform: perspective(600px) rotateX(10deg);
	}

	.card.code:has(button:last-child:hover) {
		transform: perspective(600px) rotateX(-10deg);
	}

	.card.code:has(button:first-child:active) {
		transform: perspective(600px) rotateX(30deg);
	}

	.card.code:has(button:last-child:active) {
		transform: perspective(600px) rotateX(-30deg);
	}

	.code button {
		aspect-ratio: 1/1;
		overflow: clip;
		place-content: center;
	}

	.reset {
		transition: rotate 0.1s ease-out;
	}

	.reset:active {
		rotate: -25deg;
	}
</style>
