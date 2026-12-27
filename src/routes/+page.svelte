<script>
	import Card from '#lib/components/displays/Card.svelte';
	import SpeechBubble from '#lib/components/displays/SpeechBubble.svelte';
	import DigitsInput from '#lib/components/inputs/digits/DigitsInput.svelte';
	import { resolve } from '$app/paths';
</script>

<svelte:head>
	<title>Goofy ahh website</title>
</svelte:head>

<h1>Welcome to this goofy ahh website!</h1>
<p>Let's start with something easy.</p>
<br />
<Card title="What's the secret code" activeCard={true}>
	<div class="flex flex-col gap-5 md:flex-row">
		<DigitsInput answer={123456} wrap={true} />
		<SpeechBubble>
			<p>Come back here once you've solved everything!</p>
			<p class="w-fit">
				To start, go <a class="-mx-1 inline-block px-1" href={resolve('/tutorial')}>here.</a>
			</p>
		</SpeechBubble>
	</div>
</Card>
