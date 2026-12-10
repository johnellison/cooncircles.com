<script lang="ts">
	// One leader at the centre, the circles she touches rippling outward.
	let {
		rings = ['Your team', 'Your company', 'Your family', 'Your community', 'The world'],
		centre = 'You',
		class: className = ''
	}: { rings?: string[]; centre?: string; class?: string } = $props();

	const colors = ['#C49556', '#6DAAC9', '#D5E6D3', '#BE5E4F', '#f8f2e8'];
	const step = 34;
	const r0 = 34;
</script>

<div class="relative {className}" aria-hidden="true">
	<svg viewBox="0 0 440 440" class="w-full h-auto">
		{#each rings as _, i}
			<circle cx="220" cy="220" r={r0 + step * (i + 1)} fill="none" stroke={colors[i % colors.length]} stroke-width="1.6" opacity="0.75" />
		{/each}
		<!-- waves leaving the centre -->
		{#each [0, 1, 2] as w}
			<circle class="wave" cx="220" cy="220" r={r0} fill="none" stroke="#ffffff" stroke-width="2" style="animation-delay: {w * 2}s;" />
		{/each}
		<circle cx="220" cy="220" r={r0} fill="#BE5E4F" />
		<text x="220" y="226" text-anchor="middle" fill="#ffffff" font-size="17" font-weight="700">{centre}</text>
		{#each rings as label, i}
			<text
				x="220"
				y={220 - (r0 + step * (i + 1)) + 14}
				text-anchor="middle"
				fill="#ffffff"
				font-size="12"
				font-weight="600"
				letter-spacing="0.06em"
				opacity="0.9">{label.toUpperCase()}</text
			>
		{/each}
	</svg>
</div>

<style>
	.wave {
		transform-origin: 220px 220px;
		animation: ripple 6s ease-out infinite;
		opacity: 0;
	}
	@keyframes ripple {
		0% { transform: scale(1); opacity: 0.8; }
		100% { transform: scale(6); opacity: 0; }
	}
	@media (prefers-reduced-motion: reduce) {
		.wave {
			animation: none;
		}
	}
</style>
