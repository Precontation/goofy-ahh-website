<script lang="ts">
	import Card from '#lib/components/displays/Card.svelte';
	import Button from '#lib/components/ui/Button.svelte';
	import Input from '#lib/components/ui/Input.svelte';
	import { PUZZLE_1_CODE } from '#lib/consts/codes.ts';
	import { goto } from '$app/navigation';
	import { resolve } from '$app/paths';
	import { page } from '$app/state';
	import { Send } from '@lucide/svelte';
	import { onMount } from 'svelte';

	let value = $state('');

	onMount(() => {
		const code = [...PUZZLE_1_CODE, '........', '......', '....'];
		document.title = code[0];
		let index = 0;

		const interval = setInterval(() => {
			index = (index + 1) % code.length;
			document.title = code[index];
		}, 1000);

		return () => clearInterval(interval);
	});

	function handleSend(event: SubmitEvent) {
		event?.preventDefault();
		const params = new URLSearchParams({ answer: value });
		goto(`${resolve('/2')}?${params.toString()}`);
	}
</script>

<svelte:head>
	<title>Puzzle 1 - Goofy ahh website</title>
</svelte:head>

<h1>Puzzle 1</h1>
<p>...</p>
<p>Yeah go find the answer</p>
<br />

<Card activeCard={true}>
	<h2 class="self-center">Enter code to reach puzzle 2:</h2>
	<form
		onsubmit={handleSend}
		class="flex w-full flex-col content-center items-center justify-center gap-3 rounded-round text-3xl md:flex-row"
	>
		<code class="w-full p-5 max-md:text-sm">
			{page.url.origin}/2?answer=<br /><Input
				placeholder="Type here..."
				maxlength={25}
				bind:value
			/>
		</code>
		<Button ariaLabel="send" type="submit">
			<Send class="pointer-events-none" />
		</Button>
	</form>
</Card>
