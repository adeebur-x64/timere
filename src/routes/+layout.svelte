<script lang="ts">
	import type { LayoutProps } from './$types';
	import '../../static/global.css';

	let { children }: LayoutProps = $props();
</script>

{@render children()}
