<script>
	import { ChevronLeft } from '@lucide/svelte';
</script>

<button class="card back-button" aria-label="back" onclick={() => history.back()}>
	<ChevronLeft class="[view-transition-name:back-chevron]" />
</button>

<style>
	.back-button {
		transition: scale 0.6s cubic-bezier(0.34, 1.56, 0.64, 1);
		align-self: center;
		view-transition-name: active-card;
	}

	.back-button:hover {
		scale: 110%;
	}

	.back-button:active {
		scale: 90%;
	}
</style>
