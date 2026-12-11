<script lang="ts">
	// A world built on regenerative principles: terraces and food forests, a living river,
	// homes with green roofs and solar, a wind turbine, and people gathered in a circle under a tree.
	let { class: className = '' }: { class?: string } = $props();

	const forest = [
		{ x: 60, y: 300, r: 34, c: '#5F8F5A' }, { x: 105, y: 285, r: 40, c: '#7BA66F' }, { x: 150, y: 305, r: 30, c: '#4F7D4C' },
		{ x: 610, y: 310, r: 34, c: '#7BA66F' }, { x: 655, y: 295, r: 42, c: '#5F8F5A' }, { x: 705, y: 312, r: 30, c: '#9BBF8F' },
		{ x: 820, y: 290, r: 40, c: '#4F7D4C' }, { x: 865, y: 308, r: 30, c: '#7BA66F' }
	];
	const homes = [
		{ x: 250, y: 300 }, { x: 315, y: 312 }, { x: 520, y: 305 }
	];
	const people = Array.from({ length: 9 }, (_, i) => {
		const a = (i / 9) * Math.PI * 2;
		return { x: 450 + Math.cos(a) * 46, y: 372 + Math.sin(a) * 14 };
	});
	const peopleColors = ['#BE5E4F', '#6DAAC9', '#C49556', '#765E85', '#BE5E4F', '#C49556', '#6DAAC9', '#765E85', '#675032'];
</script>

<div class="relative {className}" aria-hidden="true">
	<svg viewBox="0 0 900 420" class="w-full h-auto">
		<defs>
			<linearGradient id="regen-sky" x1="0" y1="0" x2="0" y2="1">
				<stop offset="0%" stop-color="#F4D9B5" />
				<stop offset="70%" stop-color="#F8F2E8" />
			</linearGradient>
		</defs>
		<rect width="900" height="420" fill="url(#regen-sky)" />

		<!-- sun -->
		<circle cx="700" cy="95" r="46" fill="#F2B661" opacity="0.9" />
		<circle cx="700" cy="95" r="70" fill="#F2B661" opacity="0.18" />

		<!-- birds -->
		<g class="birds" fill="none" stroke="#675032" stroke-width="2" stroke-linecap="round">
			<path d="M160 80 q8 -8 16 0 q8 -8 16 0" />
			<path d="M205 62 q6 -6 12 0 q6 -6 12 0" />
			<path d="M245 92 q6 -6 12 0 q6 -6 12 0" />
		</g>

		<!-- far hills -->
		<path d="M0 220 C 150 150, 300 170, 420 200 C 560 150, 720 140, 900 190 L900 420 L0 420 Z" fill="#B9D3AE" />

		<!-- terraced hill -->
		<path d="M0 250 C 120 170, 260 180, 380 250 L380 420 L0 420 Z" fill="#9BBF8F" />
		{#each [0, 1, 2, 3, 4] as t}
			<path d="M{20 + t * 12} {262 - t * 14} C {120} {198 - t * 10}, {250} {206 - t * 10}, {350 - t * 14} {262 - t * 14}" fill="none" stroke="#7BA66F" stroke-width="4" stroke-linecap="round" />
		{/each}

		<!-- wind turbine -->
		<g transform="translate(800 150)">
			<path d="M0 0 L-3 110 L3 110 Z" fill="#f8f2e8" stroke="#675032" stroke-width="1" />
			<g class="blades">
				<path d="M0 0 L-4 -44 L4 -44 Z" fill="#f8f2e8" stroke="#675032" stroke-width="1" />
				<path d="M0 0 L-4 -44 L4 -44 Z" fill="#f8f2e8" stroke="#675032" stroke-width="1" transform="rotate(120)" />
				<path d="M0 0 L-4 -44 L4 -44 Z" fill="#f8f2e8" stroke="#675032" stroke-width="1" transform="rotate(240)" />
			</g>
			<circle r="4" fill="#675032" />
		</g>

		<!-- near land -->
		<path d="M0 300 C 200 270, 400 290, 560 280 C 700 270, 800 280, 900 290 L900 420 L0 420 Z" fill="#C9DDBB" />

		<!-- river -->
		<path d="M560 420 C 600 380, 700 370, 720 330 C 740 295, 820 270, 900 262 L900 280 C 830 290, 770 310, 750 345 C 720 395, 640 400, 620 420 Z" fill="#6DAAC9" opacity="0.85" />

		<!-- garden rows -->
		{#each [0, 1, 2, 3] as g}
			<path d="M{120 + g * 8} {352 + g * 12} L{300 - g * 4} {352 + g * 12}" stroke="#7BA66F" stroke-width="5" stroke-linecap="round" stroke-dasharray="2 9" />
		{/each}

		<!-- food forest -->
		{#each forest as f}
			<rect x={f.x - 3} y={f.y} width="6" height={f.r} fill="#675032" />
			<circle cx={f.x} cy={f.y} r={f.r} fill={f.c} />
			<circle cx={f.x - f.r * 0.35} cy={f.y - f.r * 0.2} r={f.r * 0.18} fill="#BE5E4F" opacity="0.7" />
		{/each}

		<!-- homes with green roofs and solar -->
		{#each homes as h}
			<rect x={h.x} y={h.y} width="46" height="34" rx="4" fill="#f8f2e8" stroke="#675032" stroke-width="1.5" />
			<path d="M{h.x - 6} {h.y + 2} C {h.x + 10} {h.y - 22}, {h.x + 36} {h.y - 22}, {h.x + 52} {h.y + 2} Z" fill="#7BA66F" />
			<rect x={h.x + 8} y={h.y - 12} width="16" height="8" fill="#4E6E8E" transform="rotate(-12 {h.x + 16} {h.y - 8})" />
			<rect x={h.x + 18} y={h.y + 14} width="10" height="20" fill="#C49556" />
		{/each}

		<!-- the gathering tree and the circle of people -->
		<rect x="446" y="300" width="8" height="70" fill="#675032" />
		<circle cx="450" cy="292" r="48" fill="#5F8F5A" />
		<circle cx="425" cy="275" r="26" fill="#7BA66F" />
		<circle cx="478" cy="280" r="24" fill="#7BA66F" />
		<ellipse cx="450" cy="374" rx="60" ry="18" fill="#B9D3AE" />
		{#each people as p, i}
			<circle cx={p.x} cy={p.y - 10} r="5" fill="#675032" />
			<path d="M{p.x - 6} {p.y + 6} C {p.x - 6} {p.y - 6}, {p.x + 6} {p.y - 6}, {p.x + 6} {p.y + 6} Z" fill={peopleColors[i]} />
		{/each}
	</svg>
</div>

<style>
	.blades {
		animation: spin 9s linear infinite;
	}
	.birds {
		animation: glide 12s ease-in-out infinite alternate;
	}
	@keyframes spin {
		to { transform: rotate(360deg); }
	}
	@keyframes glide {
		from { transform: translate(0, 0); }
		to { transform: translate(60px, -12px); }
	}
	@media (prefers-reduced-motion: reduce) {
		.blades, .birds {
			animation: none;
		}
	}
</style>
