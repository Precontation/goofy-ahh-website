<script lang="ts">
	import Card from '#lib/components/displays/Card.svelte';
	import SpeechBubble from '#lib/components/displays/SpeechBubble.svelte';
	import Checklist from '#lib/components/inputs/checkbox/Checklist.svelte';
	import Button from '#lib/components/ui/Button.svelte';
	import EpicText from '#lib/components/ui/EpicText.svelte';
	import { goto } from '$app/navigation';
	import { resolve } from '$app/paths';
	import { Send } from '@lucide/svelte';
	import { fade, slide } from 'svelte/transition';

	let readyText = $state("Ready? There's only a few rules...");
	let ready = $state(false);
</script>

<svelte:head>
	<title>Tutorial - Goofy ahh website</title>
</svelte:head>

<h1>Tutorial</h1>
<br />

<Card activeCard={!ready}>
	<div class="flex flex-col items-center gap-5 md:flex-row">
		<Card
			title="Welcome!"
			description="This website's a lil thing thing idk. Basically uh hm well you kinda just solve puzzles idk. I'm too lazy to write instructions so I hope you have fun figuring out what to do!"
		></Card>
		<SpeechBubble>
			<p>
				<EpicText
					text={ready
						? "Alright, that's everything, lets go!"
						: "Ready? There's only a few rules..."}
				/>
			</p>
			{#if ready}
				<div in:slide={{ duration: 1000 }} class="-mx-7 -mb-7 p-7">
					<div in:fade={{ duration: 1000 }} class="flex items-center gap-5">
						<h2>Go!</h2>
						<Button
							ariaLabel="go"
							onclick={() => goto(resolve('1'))}
							class="[view-transition-name:active-card]"
						>
							<Send class="pointer-events-none [view-transition-name:go-send-thing-thing]" />
						</Button>
					</div>
				</div>
			{/if}
			<Checklist
				disappear={true}
				list={[
					'I will not use inspect element.',
					'I will not look anything up online.',
					'Everything stays on THIS WEBSITE.'
				]}
				onCompleted={() => (ready = true)}
			/>
		</SpeechBubble>
	</div>
</Card>
