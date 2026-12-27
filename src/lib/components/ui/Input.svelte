<script lang="ts">
	import EpicText from './EpicText.svelte';

	let {
		placeholder,
		value = $bindable(),
		maxlength
	}: { placeholder?: string; value: string; maxlength?: number } = $props();
</script>

<div class="wrapper">
	<div class="pointer-events-none absolute inset-0 whitespace-nowrap" aria-hidden="true">
		<EpicText
			text={value ? value : (placeholder ?? '')}
			class={!value ? 'text-gray-500/50 italic' : ''}
		/>
	</div>
	<input {placeholder} {maxlength} bind:value />
</div>

<style>
	.wrapper {
		display: inline-block;
		position: relative;
		font-kerning: none;
		font-variant-ligatures: none;
	}
	input {
		color: transparent;
		caret-color: black;
		min-width: 1rem;
		font: inherit;
		letter-spacing: inherit;
		padding: 0;
		border: 0;
		field-sizing: content;
	}

	input::placeholder {
		color: transparent;
	}
</style>
