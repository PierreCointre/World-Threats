<script lang="ts">
	import './layout.css';
	import favicon from '#lib/assets/favicon.svg';
	import type { LayoutProps } from './$types';
	import { fade } from 'svelte/transition';

	let { children }: LayoutProps = $props();

	import * as THREE from 'three';
	import { onMount } from 'svelte';
	import { asset, resolve } from '$app/paths';
	import { goto } from '$app/navigation';
	import { page } from '$app/state';
	import { ui } from '#lib/state.svelte.js';
	// Utilisez le point d'entrée officiel de Three.js pour les utilitaires mathématiques
	import { randInt } from 'three/src/math/MathUtils.js';

	let little_planet: HTMLCanvasElement;
	let animationId: number;
	let clock: THREE.Clock;

	let isHome = $derived(page.url.pathname === resolve('/'));

	let isBooting = $state(true);
	let bootProgress = $state(0);

	function handlePlanetClick() {
		if (isHome) {
			ui.isMenuOpen = !ui.isMenuOpen;
		} else {
			ui.isMenuOpen = false;
			goto(resolve('/'));
		}
	}

	onMount(() => {
		const bootInterval = setInterval(() => {
			if (bootProgress < 90) {
				bootProgress = Math.min(90, bootProgress + randInt(2, 12));
			}
		}, 30);

		async function initScene() {
			const offscreenCanvas = document.createElement('canvas');
			offscreenCanvas.width = 1024;
			offscreenCanvas.height = 512;
			const ctx = offscreenCanvas.getContext('2d')!;

			ctx.fillStyle = '#050505';
			ctx.fillRect(0, 0, 1024, 512);

			ctx.strokeStyle = '#00ff41';
			ctx.fillStyle = 'rgba(0, 255, 65, 0.15)';
			ctx.lineWidth = 2;

			const response = await fetch(asset('/data/countries.geo.json'));
			const geoData = await response.json();

			function drawRing(ring: number[][]) {
				ctx.beginPath();
				ring.forEach(([lon, lat], index) => {
					const x = (lon + 180) * (1024 / 360);
					const y = (90 - lat) * (512 / 180);
					if (index === 0) {
						ctx.moveTo(x, y);
					} else {
						ctx.lineTo(x, y);
					}
				});
				ctx.closePath();
				ctx.fill();
				ctx.stroke();
			}

			for (const feature of geoData.features) {
				if (!feature.geometry) continue;
				const { type, coordinates } = feature.geometry;

				if (type === 'Polygon') {
					for (const ring of coordinates) drawRing(ring);
				} else if (type === 'MultiPolygon') {
					for (const polygon of coordinates) {
						for (const ring of polygon) drawRing(ring);
					}
				}
			}

			const scene = new THREE.Scene();
			const camera = new THREE.PerspectiveCamera(
				75,
				little_planet.clientWidth / little_planet.clientHeight,
				0.1,
				1000
			);
			camera.position.z = 2.2;

			const renderer = new THREE.WebGLRenderer({ canvas: little_planet, antialias: true, alpha: true });
			renderer.setSize(little_planet.clientWidth, little_planet.clientHeight);
			renderer.setPixelRatio(Math.min(window.devicePixelRatio, 2));

			const geometry = new THREE.SphereGeometry(1, 32, 32);
			const texture = new THREE.CanvasTexture(offscreenCanvas);
			const material = new THREE.MeshBasicMaterial({ map: texture });
			const sphere = new THREE.Mesh(geometry, material);
			scene.add(sphere);

			const gridGroup = new THREE.Group();
			const lineMat = new THREE.LineBasicMaterial({
				color: 0x00ff41,
				transparent: true,
				opacity: 0.35
			});
			const R = 1.01;
			const segments = 64;

			for (const lat of [-60, -30, 0, 30, 60]) {
				const phi = (lat * Math.PI) / 180;
				const y = R * Math.sin(phi);
				const r = R * Math.cos(phi);
				const pts = [];
				for (let i = 0; i <= segments; i++) {
					const theta = (i / segments) * Math.PI * 2;
					pts.push(new THREE.Vector3(r * Math.cos(theta), y, r * Math.sin(theta)));
				}
				gridGroup.add(new THREE.Line(new THREE.BufferGeometry().setFromPoints(pts), lineMat));
			}

			for (let lon = 0; lon < 180; lon += 30) {
				const theta = (lon * Math.PI) / 180;
				const pts = [];
				for (let i = 0; i <= segments; i++) {
					const phi = (i / segments) * Math.PI * 2;
					pts.push(
						new THREE.Vector3(
							R * Math.cos(phi) * Math.cos(theta),
							R * Math.sin(phi),
							R * Math.cos(phi) * Math.sin(theta)
						)
					);
				}
				gridGroup.add(new THREE.Line(new THREE.BufferGeometry().setFromPoints(pts), lineMat));
			}

			sphere.add(gridGroup);

			clock = new THREE.Clock();

			function animate() {
				animationId = requestAnimationFrame(animate);
				const delta = clock.getDelta();
				sphere.rotation.y += 0.2 * delta;
				sphere.rotation.x += 0.0005;
				renderer.render(scene, camera);
			}

			animate();

			bootProgress = 100;
			await new Promise((r) => setTimeout(r, 250));
			isBooting = false;
		}

		initScene();

		return () => {
			clearInterval(bootInterval);
			cancelAnimationFrame(animationId);
		};
	});
</script>



<svelte:head>
	<link rel="icon" href={favicon} />
</svelte:head>

{#if isBooting}
	<div class="boot-screen" out:fade={{ duration: 400 }}>
		<div class="boot-box">
			<p class="boot-title">[ WORLD THREATS // SYSTEM INITIALIZATION ]</p>
			<div class="progress-bar">
				<div class="progress-fill" style="width: {bootProgress}%"></div>
			</div>
			<p class="boot-status">
				{bootProgress < 100 ? `LOADING GEOSPATIAL ENGINE... ${bootProgress}%` : 'SYSTEM READY.'}
			</p>
		</div>
	</div>
{/if}



{@render children()}


<button class="planet-trigger {isHome ? 'pos-center' : 'pos-top-left'}" onclick={handlePlanetClick}>
    <canvas bind:this={little_planet} class="scene-3d"></canvas>
</button>

