<script>
    import "$lib/style/app.css";

	let { children } = $props();
</script>

<svelte:head>
	<title>kyi.ro</title>
</svelte:head>

{@render children()}
