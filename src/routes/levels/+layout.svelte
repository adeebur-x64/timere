<script lang="ts">
	import type { LayoutProps } from './$types';
	import { page } from '$app/state';
	import './levels.css';

	let { children }: LayoutProps = $props();
</script>

<svelte:head>
	<title>timere - {page.url.pathname.split('/').pop()}</title>
</svelte:head>

{@render children()}
