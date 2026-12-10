<script lang="ts">
	// One leader at the centre, the circles she touches rippling outward.
	// Labels sit on a small background the colour of the section, so the ring lines never cross the words.
	let {
		rings = ['Family & friends', 'Your team', 'Your company', 'Your community', 'The world'],
		centre = 'You',
		bg = '#765E85',
		class: className = ''
	}: { rings?: string[]; centre?: string; bg?: string; class?: string } = $props();

	const colors = ['#C49556', '#6DAAC9', '#D5E6D3', '#BE5E4F', '#f8f2e8'];
	const step = 36;
	const r0 = 36;
</script>

<div class="relative {className}" aria-hidden="true">
	<svg viewBox="0 0 460 460" class="w-full h-auto">
		{#each rings as _, i}
			<circle cx="230" cy="230" r={r0 + step * (i + 1)} fill="none" stroke={colors[i % colors.length]} stroke-width="1.2" opacity="0.35" />
		{/each}
		<!-- waves leaving the centre -->
		{#each [0, 1, 2] as w}
			<circle class="wave" cx="230" cy="230" r={r0} fill="none" stroke="#ffffff" stroke-width="1.5" style="animation-delay: {w * 2}s;" />
		{/each}
		<circle cx="230" cy="230" r={r0} fill="#BE5E4F" />
		<text x="230" y="236" text-anchor="middle" fill="#ffffff" font-size="18" font-weight="700">{centre}</text>
		{#each rings as label, i}
			{@const r = r0 + step * (i + 1)}
			{@const w = label.length * 8 + 20}
			<rect x={230 - w / 2} y={230 - r - 10} width={w} height="20" rx="10" fill={bg} />
			<text x="230" y={230 - r + 4} text-anchor="middle" fill="#ffffff" font-size="12" font-weight="700" letter-spacing="0.06em">{label.toUpperCase()}</text>
		{/each}
	</svg>
</div>

<style>
	.wave {
		transform-origin: 230px 230px;
		animation: ripple 6s ease-out infinite;
		opacity: 0;
	}
	@keyframes ripple {
		0% { transform: scale(1); opacity: 0.6; }
		100% { transform: scale(6); opacity: 0; }
	}
	@media (prefers-reduced-motion: reduce) {
		.wave {
			animation: none;
		}
	}
</style>
