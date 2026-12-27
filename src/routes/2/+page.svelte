<script>
	import Card from '#lib/components/displays/Card.svelte';
	import ErrorDisplay from '#lib/components/displays/ErrorDisplay.svelte';
	import { PUZZLE_1_CODE } from '#lib/consts/codes.ts';
	import { page } from '$app/state';

	let answer = $derived(page.url.searchParams.get('answer'));
</script>

<svelte:head>
	<title>Puzzle 2 - Goofy ahh website</title>
</svelte:head>
{#if answer === PUZZLE_1_CODE}
	<h1>Correct!</h1>
	<h1>Puzzle 2!</h1>
	<br />

	<Card activeCard={true}>
		<h2 class="self-center">Unfinished</h2>
	</Card>
{:else}
	<ErrorDisplay
		pageTitle="Wrong answer!"
		cardTitle="Incorrect code..."
		cardDescription="You got this!"
		gooberSpeech="If you want a hint, go back and just look up... unless you use a couple specific vertical-style browsers :)"
	/>
{/if}
