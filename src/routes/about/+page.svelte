
<svelte:head>
	<title>About | World Threats</title>
</svelte:head>

<script>
  // Vos 4 blocs de texte
  const blocs = [
    { id: 'grand', titre: '[ MISSION & ARCHITECTURE ]', texte: 'This project started as a fun, hands-on way to learn Svelte. To make it meaningful, I set out to make the geopolitical and historical evolution of cyberattacks from 2000 to the present day interactive and tangible. Under the hood, it pairs a SvelteKit and WebGL (Three.js / Deck.gl) frontend with an automated Python ETL pipeline running nightly via GitHub Actions to fetch and clean the latest incident data.' },
    { id: 'haut', titre: '[ OPERATOR ]', texte: 'I\'m Pierre Cointre, a 4th-year Computer Science student at Polytech Tours during the creation of this project. Passionate about computing from an early age, you can learn more about my work and background via the links below.', liens: [
				{ label: '[ GITHUB ]', url: 'https://github.com/PierreCointre' },
				{ label: '[ LINKEDIN ]', url: 'https://www.linkedin.com/in/pierre-cointre' }
			]},
    { id: 'bas1', titre: '[ DATA & OPEN SOURCE ]', texte: 'Data and open source information goes here.' },
    { id: 'bas2', titre: '[ LEGAL & DISCLAIMER ]', texte: 'Built strictly for educational and analytical visualization using public OSINT datasets. No offensive intent, no cookies, and zero user tracking.' }
  ];
</script>

<main class="about-container">
	<div class="bento-grid">
		{#each blocs as bloc}
			<article class="card {bloc.id}">
				<h2>{bloc.titre}</h2>
				<p>{bloc.texte}</p>

				{#if bloc.liens}
					<div class="links">
						{#each bloc.liens as lien}
							<a href={lien.url} target="_blank" rel="noopener noreferrer" class="link-btn">
								{lien.label}
							</a>
						{/each}
					</div>
				{/if}
			</article>
		{/each}
	</div>
</main>

<style>
	.about-container {
		min-height: 100vh;
		padding: 7.5rem 2rem 3rem 2rem;
		display: flex;
		align-items: center;
		justify-content: center;
		background-color: #050505;
	}

	.bento-grid {
		width: 100%;
		max-width: 1050px;
		display: grid;
		gap: 1.5rem;
		grid-template-columns: 1.1fr 1fr 1fr;
		grid-template-areas:
			'grand haut haut'
			'grand bas1 bas2';
	}

	.card {
		background: rgba(5, 18, 9, 0.75);
		border: 1px solid rgba(0, 255, 65, 0.45);
		border-radius: 16px;
		padding: 1.75rem;
		color: #d4f7dc;
		font-family: 'Courier New', Courier, monospace;
		box-shadow: 0 0 18px rgba(0, 255, 65, 0.12);
		display: flex;
		flex-direction: column;
		justify-content: flex-start;
		transition:
			border-color 0.25s ease,
			box-shadow 0.25s ease,
			transform 0.25s ease;
	}

	.links {
		display: flex;
		flex-wrap: wrap;
		gap: 0.85rem;
		margin-top: auto;
		padding-top: 1.25rem;
	}

	.card:hover {
		border-color: #00ff41;
		box-shadow: 0 0 25px rgba(0, 255, 65, 0.28);
		transform: translateY(-3px);
	}

	.card h2 {
		color: #00ff41;
		font-size: 1.1rem;
		font-weight: bold;
		letter-spacing: 2px;
		margin: 0 0 1rem 0;
		text-shadow: 0 0 8px rgba(0, 255, 65, 0.45);
	}

	.card p {
		margin: 0;
		line-height: 1.65;
		font-size: 0.95rem;
		color: rgba(212, 247, 220, 0.88);
	}

	.grand {
		grid-area: grand;
	}
	.haut {
		grid-area: haut;
	}
	.bas1 {
		grid-area: bas1;
	}
	.bas2 {
		grid-area: bas2;
	}

	.links {
		display: flex;
		flex-wrap: wrap;
		gap: 0.85rem;
		margin-top: 1.25rem;
	}

	.link-btn {
		padding: 0.55rem 1rem;
		border: 1px solid #00ff41;
		border-radius: 10px;
		color: #00ff41;
		text-decoration: none;
		font-size: 0.85rem;
		font-weight: bold;
		letter-spacing: 1.5px;
		transition:
			background 0.2s ease,
			color 0.2s ease,
			box-shadow 0.2s ease;
	}

	.link-btn:hover {
		background: #00ff41;
		color: #050505;
		box-shadow: 0 0 15px #00ff41;
	}

	@media (max-width: 850px) {
		.bento-grid {
			grid-template-columns: 1fr;
			grid-template-areas:
				'grand'
				'haut'
				'bas1'
				'bas2';
		}
	}
</style>