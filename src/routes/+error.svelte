<script lang="ts">
	import ErrorDisplay from '#lib/components/displays/ErrorDisplay.svelte';
	import { page } from '$app/state';
</script>

<svelte:head>
	<title>{page.status === 404 ? 'Close!' : `Error ${page.status}`}</title>
</svelte:head>

<main>
	{#if page.status === 404}
		<ErrorDisplay
			pageTitle="404"
			pageSubtitle="Not Found"
			cardTitle="Almost!"
			cardDescription="Not quite the correct URL, but let's hope you're on the right track! Let's also hope that you were actually trying to solve the puzzle and didn't just randomly get this without you understanding :)"
			gooberSpeech="Hi guys!! im goofy goober, the gooberful mascot of this gooberful website. idk what to say
				so im just gonna sing a song. uh ok 1 2 3 go ronny drops his engine, godoh do do do dodo,
				ronny ok idk what goes after that so next up we have lalalalallalalalalalalalalalala isnt
				that a great song? yeah ok bye now!"
			activeCard={true}
		/>
	{:else}
		<h1>{page.status}</h1>
		<p>{page.error?.message ?? 'Something went wrong.'}</p>
	{/if}
</main>
