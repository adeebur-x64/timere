<script lang="ts">
	import type { LayoutProps } from './$types';
	import '../../static/global.css';

	let { children }: LayoutProps = $props();
</script>

<svelte:head>
	<title>timere</title>
</svelte:head>

{@render children()}
