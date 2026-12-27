<script lang="ts">
	import GoofyGoober from '#lib/assets/goofy-goober.png';
	import BackButton from '../ui/BackButton.svelte';
	import Card from './Card.svelte';
	import SpeechBubble from './SpeechBubble.svelte';

	let {
		pageTitle,
		pageSubtitle,
		cardTitle,
		cardDescription,
		gooberSpeech,
		activeCard = false
	}: {
		pageTitle?: string;
		pageSubtitle?: string;
		cardTitle?: string;
		cardDescription?: string;
		gooberSpeech?: string;
		activeCard?: boolean;
	} = $props();
</script>

<div class="flex gap-5">
	<BackButton />
	<h1>{pageTitle}</h1>
</div>
<p>{pageSubtitle}</p>
<br />
<Card title={cardTitle} description={cardDescription} {activeCard}>
	{#if gooberSpeech}
		<div class="flex flex-col md:flex-row">
			<img
				src={GoofyGoober}
				alt="Mascot"
				class="pointer-events-none w-100 animate-bounce select-none [image-rendering:pixelated]"
			/>
			<SpeechBubble>
				<p>
					{gooberSpeech}
				</p>
			</SpeechBubble>
		</div>
	{/if}
</Card>
