<script lang="ts">
	import Footer from '$lib/components/Layout/Footer.svelte';
	import Sidebar from '$lib/components/Layout/Sidebar.svelte';
	import Preload from '$lib/components/Layout/Preload.svelte';
	import '../app.css';
	
	let { children } = $props();
</script>

<div>
	<Preload />
	<Sidebar />
	{@render children()}
	<Footer />
</div>
