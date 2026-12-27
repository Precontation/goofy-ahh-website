<script>
	import Card from '#lib/components/displays/Card.svelte';
	import ErrorDisplay from '#lib/components/displays/ErrorDisplay.svelte';
	import Button from '#lib/components/ui/Button.svelte';
	import { PUZZLE_1_CODE } from '#lib/consts/codes.ts';
	import { page } from '$app/state';
	import { Send } from '@lucide/svelte';

	let answer = $derived(page.url.searchParams.get('answer'));
</script>

{#if answer === PUZZLE_1_CODE}
	<h1>Correct!</h1>
	<h1>Puzzle 2!</h1>

	<Card activeCard={true}>
		<h2 class="self-center">
			Enter code to reach puzzle 2:
			<Button ariaLabel="send"><Send /></Button>
		</h2>
	</Card>
{:else}
	<ErrorDisplay
		pageTitle="Wrong answer!"
		cardTitle="Incorrect code..."
		cardDescription="You got this!"
		gooberSpeech="If you want a hint, just look up... unless you use a couple specific vertical-style browsers :)"
	/>
{/if}
