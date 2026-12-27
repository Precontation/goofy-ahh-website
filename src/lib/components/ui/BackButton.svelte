<script>
	import { ChevronLeft } from '@lucide/svelte';
	import Button from './Button.svelte';
</script>

<Button ariaLabel="back" onclick={() => history.back()} class="[view-transition-name:active-card]">
	<ChevronLeft class="[view-transition-name:back-chevron]" />
</Button>
