<script lang="ts">
	import GoofyGoober from '#lib/assets/goofy-goober.png';
	import Card from '#lib/components/ui/Card.svelte';
	import SpeechBubble from '#lib/components/ui/SpeechBubble.svelte';
	import { page } from '$app/state';
</script>

<svelte:head>
	<title>{page.status === 404 ? 'Close!' : `Error ${page.status}`}</title>
</svelte:head>

<main>
	{#if page.status === 404}
		<h1>404</h1>
		<p>Not Found</p>
		<br />
		<Card
			title="Almost!"
			description="Not quite the correct URL, but let's hope you're on the right track! Let's also hope that you were actually trying to solve the puzzle and didn't just randomly get this without you understanding :)"
		>
			<div class="flex">
				<img
					src={GoofyGoober}
					alt="Mascot"
					class="pointer-events-none w-100 animate-bounce select-none [image-rendering:pixelated]"
				/>
				<SpeechBubble>
					<p>
						Hi guys!! im goofy goober, the gooberful mascot of this gooberful website. idk what to
						say so im just gonna sing a song. uh ok 1 2 3 go ronny drops his engine, godoh do do do
						dodo, ronny ok idk what goes after that so next up we have
						lalalalallalalalalalalalalalala isnt that a great song? yeah ok bye now!
					</p>
				</SpeechBubble>
			</div>
		</Card>
	{:else}
		<h1>{page.status}</h1>
		<p>{page.error?.message ?? 'Something went wrong.'}</p>
	{/if}
</main>
