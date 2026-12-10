<script lang="ts">
	// A small hand-drawn butterfly that drifts and flaps. Stays still for people who prefer reduced motion.
	let {
		class: className = '',
		color = '#BE5E4F',
		size = 40,
		duration = 18,
		delay = 0
	}: { class?: string; color?: string; size?: number; duration?: number; delay?: number } = $props();
</script>

<div
	class="butterfly pointer-events-none absolute {className}"
	style="--dur:{duration}s; --delay:{delay}s; width:{size}px; height:{size}px;"
	aria-hidden="true"
>
	<svg viewBox="0 0 64 64" width={size} height={size}>
		<g class="wing wing-left" style="transform-origin: 32px 32px;">
			<path d="M31 30 C 20 8, 2 10, 6 26 C 9 36, 22 36, 31 33 Z" fill={color} opacity="0.85" />
			<path d="M31 35 C 22 38, 10 46, 16 54 C 21 59, 28 50, 31 39 Z" fill={color} opacity="0.65" />
		</g>
		<g class="wing wing-right" style="transform-origin: 32px 32px;">
			<path d="M33 30 C 44 8, 62 10, 58 26 C 55 36, 42 36, 33 33 Z" fill={color} opacity="0.85" />
			<path d="M33 35 C 42 38, 54 46, 48 54 C 43 59, 36 50, 33 39 Z" fill={color} opacity="0.65" />
		</g>
		<path d="M32 24 L32 44" stroke="#675032" stroke-width="2.2" stroke-linecap="round" />
		<path d="M32 24 C 30 18, 27 15, 25 14 M32 24 C 34 18, 37 15, 39 14" stroke="#675032" stroke-width="1.2" fill="none" stroke-linecap="round" />
	</svg>
</div>

<style>
	.butterfly {
		animation: drift var(--dur) ease-in-out var(--delay) infinite alternate;
		z-index: 1;
	}
	.wing-left {
		animation: flap-left 0.9s ease-in-out infinite alternate;
	}
	.wing-right {
		animation: flap-right 0.9s ease-in-out infinite alternate;
	}
	@keyframes flap-left {
		from { transform: scaleX(1); }
		to { transform: scaleX(0.35); }
	}
	@keyframes flap-right {
		from { transform: scaleX(1); }
		to { transform: scaleX(0.35); }
	}
	@keyframes drift {
		0% { transform: translate(0, 0) rotate(-8deg); }
		25% { transform: translate(60px, -40px) rotate(6deg); }
		50% { transform: translate(120px, 10px) rotate(-4deg); }
		75% { transform: translate(70px, 50px) rotate(10deg); }
		100% { transform: translate(160px, -20px) rotate(-6deg); }
	}
	@media (prefers-reduced-motion: reduce) {
		.butterfly,
		.wing-left,
		.wing-right {
			animation: none;
		}
	}
</style>
