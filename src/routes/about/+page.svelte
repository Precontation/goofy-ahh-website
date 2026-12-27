<script>
	import Avatar from '#lib/assets/avatar.png';
	import Card from '#lib/components/displays/Card.svelte';
	import SpeechBubble from '#lib/components/displays/SpeechBubble.svelte';
	import BackButton from '#lib/components/ui/BackButton.svelte';
</script>

<svelte:head>
	<title>About - Goofy ahh website</title>
</svelte:head>

<div class="flex gap-5">
	<BackButton />
	<h1>About this website!</h1>
</div>

<p>Tl;dr: i was bored and decided to have some fun with ui</p>
<br />
<Card
	title="Who am I, exactly? (And more importantly, what's this site?)"
	description="The names 'contation. Precontation"
>
	<div class="flex flex-col gap-5 md:flex-row">
		<img
			src={Avatar}
			alt="Precontation's avatar"
			class="aspect-square w-75 self-center rounded-round"
		/>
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
