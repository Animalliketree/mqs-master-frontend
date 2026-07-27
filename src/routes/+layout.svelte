<script lang="ts">
	import favicon from '$lib/assets/favicon.svg';

	let { children } = $props();
</script>

<svelte:head>
	<link rel="icon" href={favicon} />
</svelte:head>

<style>
    :global {
        body {
            display: grid;
            grid-template-areas: "header header" "menu content" "footer footer";
            grid-template-columns: 1fr 6fr;
            height: fit-content;
        }
        header {
            grid-area: header;
            background-color: darkslategrey;
            color: aliceblue;
            font-family: 'Gill Sans', 'Gill Sans MT', Calibri, 'Trebuchet MS', sans-serif;
            font-size: 24px;
            text-align: center;
            padding: 7px;
        }
        nav.main {
            grid-area: menu;
            display: flex;
            flex-direction: column;
            background-color: darkslategray;
            text-align: center;
            font-size: 24px;
        }
        nav a {
            color: aliceblue;
            text-decoration: none;
            padding: 5px;
        }
        footer {
            grid-area: footer;
            text-align: center;
        }
    }
</style>

<header>MQS Master</header>
<nav class="main">
    <a href="/">Dashboard</a>
    <a href="/portfolios/one">Portfolios</a>
    <a href="/log">Log</a>
    <a href="/settings">Settings</a>
</nav>

<footer>MQS Master (Footer)</footer>

{@render children()}
