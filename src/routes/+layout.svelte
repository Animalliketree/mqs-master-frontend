<script lang="ts">
	import favicon from '$lib/assets/favicon.svg';

	let { children } = $props();
</script>

<svelte:head>
	<link rel="icon" href={favicon} />
</svelte:head>

<style>
    :global {
        html {
            font-size: 16px;
        }
        body {
            display: grid;
            grid-template-areas: "header header" "menu content";
            grid-template-rows: 1fr 20fr;
            grid-template-columns: 1fr 6fr;
            height: 100vh;
        }
        header {
            grid-area: header;
            grid-row: 1;
            background-color: darkslategrey;
            color: aliceblue;
            font-family: 'Gill Sans', 'Gill Sans MT', Calibri, 'Trebuchet MS', sans-serif;
            font-size: 1.5rem;
            text-align: center;
            padding: 10px;
        }
        nav.main {
            grid-area: menu;
            grid-row: 2;
            display: flex;
            flex-direction: column;
            background-color: darkslategray;
            text-align: center;
            font-size: 1rem;
        }
        nav.main h1 {
            color: aliceblue;
            font-size: 1.5rem;
            padding: 5px;
        }
        nav.main a {
            color: aliceblue;
            text-decoration: none;
            padding: 5px;
        }
        div {
            grid-area: content;
            grid-row: 2;
        }
    }
</style>

<header>
    <p>MQS Master</p>

</header>
<nav class="main">
    <h1>Porfolios</h1>
    <div><a href="/">a</a><a href="/">b</a></div>
    <a href="/portfolios/one">Portfolios</a>
    <a href="/settings">Settings</a>
</nav>

{@render children()}
