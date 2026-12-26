<script>
	import Card from '#lib/components/ui/Card.svelte';
	import CodeInput from '#lib/components/ui/CodeInput/CodeInput.svelte';
</script>

<h1>Welcome to this goofy ahh website!</h1>
<p>Let's start with something easy.</p>
<br />
<Card title="What's the secret code" description="Look everywhere :)" activeCard={true}>
	<CodeInput answer={123456} wrap={true} />
</Card>
