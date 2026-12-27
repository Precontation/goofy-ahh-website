<script lang="ts">
	import { flip } from 'svelte/animate';
	import { quintOut } from 'svelte/easing';
	import { slide } from 'svelte/transition';

	let { text, class: className }: { text: string; class?: string } = $props();
	let chars: { char: string; id: string }[] = $derived.by(() => {
		let newChars = new Map<string, number>();
		return [...text].map((char) => {
			const charId = (newChars.get(char) ?? 0) + 1;
			newChars.set(char, charId);
			return { char, id: char + charId };
		});
	});
</script>

<span class="sr-only">{text}</span>
{#each chars as char (char.id)}
	<span
		aria-hidden="true"
		class={['inline-block align-top whitespace-pre', className]}
		animate:flip={{ duration: 1000, easing: quintOut }}
		transition:slide={{ duration: 500 }}
	>
		{char.char}
	</span>
{/each}
