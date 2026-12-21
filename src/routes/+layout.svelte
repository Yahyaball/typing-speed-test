<script lang="ts">
	import './layout.css';
	import type { LayoutProps } from './$types';

	let { children }: LayoutProps = $props();
</script>

<svelte:head>
	<title>Typing Speed Test - Type as fast as you can in 60 seconds</title>
</svelte:head>

{@render children()}
