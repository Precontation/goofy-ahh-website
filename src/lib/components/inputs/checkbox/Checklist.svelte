<script lang="ts">
	import { slide } from 'svelte/transition';
	import Checkbox from './Checkbox.svelte';

	let {
		list,
		disappear,
		onCompleted
	}: {
		list: string[];
		disappear: boolean;
		onCompleted?: () => void;
	} = $props();
	let newList: { name: string; checked: boolean }[] = $derived(
		list.map((el) => ({ name: el, checked: false }))
	);

	const completed = (): boolean => {
		return newList.every((el) => el.checked);
	};

	const onChanged = () => {
		if (disappear) return; // Handle completion logic seperately
		if (onCompleted && completed()) onCompleted();
	};

	const onDisappear = (index: number) => {
		newList = newList.filter((_, idx) => idx !== index);
		if (onCompleted && completed()) {
			// Give a tiny bit of timeout for... idk aura
			setTimeout(() => {
				onCompleted();
			}, 500);
		}
	};
</script>

{#each newList as item, i (item)}
	<div out:slide={{ duration: 500 }}>
		<Checkbox
			name={item.name}
			checked={item.checked}
			onDisappear={disappear ? () => onDisappear(i) : undefined}
			{onChanged}
		/>
	</div>
{/each}
