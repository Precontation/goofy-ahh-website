<script>
	import Avatar from '#lib/assets/avatar.png';
	import Card from '#lib/components/ui/Card.svelte';
	import SpeechBubble from '#lib/components/ui/SpeechBubble.svelte';
	import { ChevronLeft } from '@lucide/svelte';
</script>

<div class="flex items-center gap-5">
	<button
		class="card back-button [view-transition-name:active-card]"
		aria-label="back"
		onclick={() => history.back()}
	>
		<ChevronLeft class="[view-transition-name:back-chevron]" />
	</button>
	<h1>About this website!</h1>
</div>

<p>Tl;dr: i was bored and decided to have some fun with ui</p>
<br />
<Card
	title="Who am I, exactly? (And more importantly, what's this site?)"
	description="The names 'contation. Precontation"
>
	<div class="flex gap-5">
		<img src={Avatar} alt="Precontation's avatar" class="h-75 w-75 self-center rounded-round" />
		<SpeechBubble>
			<p>
				Hello! I go by Precontation online, and I like making a bunch of dumb websites and projects
				that I'll never finish! This is one of these. So anyway, in theory, this website should be a
				bit of a puzzlebox. Each page gets you deeper and deeper into more and more pages through
				finding codes in more and more unique ways until you've solved it all! I also had fun making
				a full entire UI system with fun flippers and stuff. Uhhh yeah thats it ok cya bye go solve
				some stuff!
			</p>
		</SpeechBubble>
	</div>
</Card>

<style>
	.back-button {
		transition: scale 0.2s ease-in-out;
	}

	.back-button:hover {
		scale: 110%;
	}

	.back-button:active {
		scale: 90%;
	}
</style>
