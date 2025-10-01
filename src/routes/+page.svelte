<script lang="ts">
	import DataFlowVisualization from '$lib/DataFlowVisualization.svelte';
	import TikTokHook from '$lib/TikTokHook.svelte';
</script>

<svelte:head>
	<title>Interactive Data Flow Visualization</title>
	<meta
		name="description"
		content="Real-time data flow network visualization with professional tech aesthetics"
	/>
</svelte:head>

<main>
	<TikTokHook />
	<DataFlowVisualization />
</main>

<style>
	main {
		margin: 0;
		padding: 0;
		min-height: 100vh;
	}
</style>
