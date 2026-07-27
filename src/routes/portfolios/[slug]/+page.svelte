<style>
section div div {
    border: 2px;
    border-color: black;
    border-style: solid;
    padding: 10px;
    margin: 10px;
}
#summary {
    display: grid;
    grid-template-columns: 1fr 2fr;
}
</style>

<nav id="portfolios">
    <a class="portfolios" href="one">Portfolio 1</a>
    <a class="portfolios" href="two">Portfolio 2</a>
    <a class="portfolios" href="three">Portfolio 3</a>
</nav>

<div>
    <section>
        <h1>Portfolio Name</h1>
    </section>
    <section>
        <h1>Summary</h1>
        <div id="summary">
            <div style="grid-column: 1;">
                <h2>Start Date</h2>
                <p>YYYY-MM-DD</p>
                <h2>End Date</h2>
                <p>YYYY-MM-DD</p>
                <h2>Starting Capital</h2>
                <p>$1,000,000.00</p>
                <h1>Final Capital</h1>
                <p>$1,200,345.12</p>
            </div>
            <div style="grid-column: 2;">
                grid
            </div>
        </div>
    </section>
</div>
