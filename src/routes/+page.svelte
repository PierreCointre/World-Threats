<script>
	import { fly } from 'svelte/transition';
	import { backOut } from 'svelte/easing';
	import { resolve } from '$app/paths';
	import { ui } from '#lib/state.svelte.js';
	let title = $state('World Threats');
</script>

<svelte:head>
    <title>{title}</title>
</svelte:head>

<main class="viewport">
	<h1 class="hacker-title">{title}</h1>

	<div class="hub">
		{#if ui.isMenuOpen}
		<a
			href="/globe"
			class="cyber-btn top-left"
			transition:fly={{ x: 90, y: 70, duration: 350, easing: backOut }}
		>
			[ 3D GLOBE ]
		</a>

		<a
			href="/map"
			class="cyber-btn top-right"
			transition:fly={{ x: -90, y: 70, duration: 350, delay: 50, easing: backOut }}
		>
			[ 2D MAP ]
		</a>

		<a
			href="/analytics"
			class="cyber-btn bottom-left"
			transition:fly={{ x: 90, y: -70, duration: 350, delay: 100, easing: backOut }}
		>
			[ ANALYTICS ]
		</a>

		<a
			href={resolve('/about')}
			class="cyber-btn bottom-right"
			transition:fly={{ x: -90, y: -70, duration: 350, delay: 150, easing: backOut }}
		>
			[ ABOUT ]
		</a>
		{/if}
	</div>
	<p class="hint" class:hidden={ui.isMenuOpen}>
	[ CLICK PLANET ]
	</p>
</main>

<style>
	
</style>