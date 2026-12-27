<script module>
	let count = $state(0);
</script>

<script>
	import { onMount } from 'svelte';

	let { children } = $props();

	onMount(() => {
		count++;
		return () => count--;
	});
</script>

<aside class="speech-bubble" style:view-transition-name={count === 1 ? 'speech-bubble' : 'none'}>
	{@render children()}
</aside>

<style>
	@reference '#layout.css';

	.speech-bubble {
		position: relative;
		background: white;
		height: fit-content;
		align-self: center;
		width: 100%;
		padding: 3em;
		align-content: center;
		border-radius: var(--radius-round);
	}

	.speech-bubble:after {
		content: '';
		position: absolute;
		left: 0;
		top: 50%;
		width: 0;
		height: 0;
		border: 1em solid transparent;
		border-right-color: white;
		border-left: 0;
		margin-top: -1em;
		margin-left: -0.75em;
	}

	::view-transition-old(speech-bubble),
	::view-transition-new(speech-bubble) {
		height: 100%;
	}

	::view-transition-group(speech-bubble) {
		animation-duration: 1s;
		animation-timing-function: cubic-bezier(0.34, 1.56, 0.64, 1);
	}

	@variant max-md {
		.speech-bubble:after {
			content: '';
			position: absolute;
			top: 0;
			left: 50%;
			width: 0;
			height: 0;
			border: 1em solid transparent;
			border-bottom-color: white;
			border-top: 0;
			margin-left: -1em;
			margin-top: -0.75em;
		}
	}
</style>
