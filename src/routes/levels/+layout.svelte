<script lang="ts">
	import type { LayoutProps } from './$types';
	import { page } from '$app/state';
	import './levels.css';

	let { children }: LayoutProps = $props();

	$effect(() => {
		const slug = page.url.pathname.split('/').pop();
		if (slug === 'level0') {
			localStorage.setItem('timere_shard_1', 'bread');
		} else if (slug === 'fourstarsperhaps') {
			localStorage.setItem('timere_shard_2', 'crum');
		} else if (slug === 'echobetween') {
			localStorage.setItem('timere_shard_3', 'bs');
		}
	});
</script>

<svelte:head>
	<title>timere - {page.url.pathname.split('/').pop()}</title>
</svelte:head>

{@render children()}
