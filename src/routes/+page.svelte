<script>
	import Card from '#lib/components/displays/Card.svelte';
	import DigitsInput from '#lib/components/inputs/digits/DigitsInput.svelte';
</script>

<h1>Welcome to this goofy ahh website!</h1>
<p>Let's start with something easy.</p>
<br />
<Card title="What's the secret code" description="Look everywhere :)" activeCard={true}>
	<DigitsInput answer={123456} wrap={true} />
</Card>
