<script lang="ts">
	// A dream-like sky: one woman at the centre, the circles she holds together floating around her,
	// joined to her by soft threads. Stars twinkle, circles drift. Still for reduced motion.
	let { class: className = '' }: { class?: string } = $props();

	const circles = [
		{ label: 'Children', x: 150, y: 120, r: 58, color: '#C49556' },
		{ label: 'Family', x: 330, y: 70, r: 62, color: '#BE5E4F' },
		{ label: 'Wider family', x: 520, y: 115, r: 60, color: '#6DAAC9' },
		{ label: 'Friends', x: 600, y: 285, r: 56, color: '#D5E6D3' },
		{ label: 'Community', x: 430, y: 380, r: 62, color: '#C49556' },
		{ label: 'Work', x: 200, y: 365, r: 58, color: '#6DAAC9' },
		{ label: 'The world', x: 85, y: 250, r: 52, color: '#BE5E4F' }
	];
	const cx = 350;
	const cy = 235;
	const stars = Array.from({ length: 38 }, (_, i) => ({
		x: (i * 173) % 700,
		y: (i * 97) % 460,
		r: (i % 3) * 0.6 + 0.8,
		d: (i % 7) * 0.6
	}));
</script>

<div class="relative {className}" aria-hidden="true">
	<svg viewBox="0 0 700 460" class="w-full h-auto">
		<defs>
			<radialGradient id="dream-sky" cx="50%" cy="50%" r="70%">
				<stop offset="0%" stop-color="#8E77A0" />
				<stop offset="100%" stop-color="#4E3D5C" />
			</radialGradient>
			<filter id="dream-glow" x="-50%" y="-50%" width="200%" height="200%">
				<feGaussianBlur stdDeviation="10" />
			</filter>
		</defs>
		<rect width="700" height="460" rx="32" fill="url(#dream-sky)" />

		<!-- stars -->
		{#each stars as s}
			<circle class="star" cx={s.x} cy={s.y} r={s.r} fill="#f8f2e8" style="animation-delay:{s.d}s" />
		{/each}
		<!-- crescent moon -->
		<path d="M640 40 A 26 26 0 1 0 662 82 A 20 20 0 1 1 640 40 Z" fill="#f8f2e8" opacity="0.85" />

		<!-- threads from her to each circle -->
		{#each circles as c}
			<path d="M{cx} {cy} Q {(cx + c.x) / 2 + 20} {(cy + c.y) / 2 - 30} {c.x} {c.y}" stroke="#f8f2e8" stroke-width="1.2" stroke-dasharray="3 6" fill="none" opacity="0.55" />
		{/each}

		<!-- the circles she holds together -->
		{#each circles as c, i}
			<g class="float" style="animation-delay:{-i * 1.3}s">
				<circle cx={c.x} cy={c.y} r={c.r} fill={c.color} opacity="0.35" filter="url(#dream-glow)" />
				<circle cx={c.x} cy={c.y} r={c.r * 0.72} fill={c.color} opacity="0.55" />
				<text x={c.x} y={c.y + 5} text-anchor="middle" fill="#ffffff" font-size="14" font-weight="700">{c.label}</text>
			</g>
		{/each}

		<!-- her, at the centre -->
		<circle cx={cx} cy={cy} r="62" fill="#f8f2e8" opacity="0.25" filter="url(#dream-glow)" />
		<circle cx={cx} cy={cy} r="44" fill="#f8f2e8" />
		<circle cx={cx} cy={cy - 12} r="11" fill="#765E85" />
		<path d="M{cx - 20} {cy + 26} C {cx - 18} {cy + 6}, {cx + 18} {cy + 6}, {cx + 20} {cy + 26} Z" fill="#765E85" />
		<path d="M{cx - 14} {cy - 14} C {cx - 22} {cy - 34}, {cx + 22} {cy - 34}, {cx + 14} {cy - 14}" stroke="#765E85" stroke-width="4" fill="none" stroke-linecap="round" />
	</svg>
</div>

<style>
	.star {
		animation: twinkle 3.5s ease-in-out infinite alternate;
	}
	.float {
		animation: float 7s ease-in-out infinite alternate;
	}
	@keyframes twinkle {
		from { opacity: 0.2; }
		to { opacity: 1; }
	}
	@keyframes float {
		from { transform: translateY(-6px); }
		to { transform: translateY(6px); }
	}
	@media (prefers-reduced-motion: reduce) {
		.star, .float {
			animation: none;
		}
	}
</style>
