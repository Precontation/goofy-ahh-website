<script>
	import { ChevronLeft } from '@lucide/svelte';
</script>

<div class="flex items-center gap-5">
	<button
		class="card back-button [view-transition-name:active-card]"
		aria-label="back"
		onclick={() => history.back()}
	>
		<ChevronLeft class="[view-transition-name:back-chevron]" />
	</button>
	<h1>Precontation</h1>
</div>

<p>
	This is just my personal website; visit the full page <a
		href="https://precontation.me"
		target="_blank"
		rel="noopener noreferrer"
	>
		here
	</a>
</p>
<br />
<iframe
	src="https://precontation.me"
	class="h-125 w-full rounded-round bg-black"
	title="Precontation Website"
></iframe>

<style>
	.back-button {
		transition: scale 0.2s ease-in-out;
	}

	.back-button:hover {
		scale: 110%;
	}

	.back-button:active {
		scale: 90%;
	}
</style>
