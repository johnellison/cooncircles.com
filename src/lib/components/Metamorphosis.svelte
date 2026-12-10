<script lang="ts">
	// Cocoon → opening → butterfly, hanging from one branch. Three labels under the three stages.
	let { labels = ['', '', ''], class: className = '' }: { labels?: string[]; class?: string } = $props();
</script>

<div class="relative {className}" aria-hidden="true">
	<svg viewBox="0 0 600 190" class="w-full h-auto">
		<!-- branch -->
		<path d="M10 22 C 150 8, 300 34, 590 16" stroke="#675032" stroke-width="4" fill="none" stroke-linecap="round" />
		<path d="M120 15 C 128 4, 140 2, 150 6 M420 24 C 430 12, 445 10, 455 14" stroke="#675032" stroke-width="2.5" fill="none" stroke-linecap="round" />
		<ellipse cx="140" cy="8" rx="9" ry="4" fill="#9BBF8F" transform="rotate(-20 140 8)" />
		<ellipse cx="447" cy="12" rx="9" ry="4" fill="#9BBF8F" transform="rotate(15 447 12)" />

		<!-- 1. cocoon -->
		<g class="sway" style="transform-origin: 100px 20px;">
			<path d="M100 20 V40" stroke="#675032" stroke-width="1.5" />
			<path d="M100 40 C 82 52, 80 98, 100 128 C 120 98, 118 52, 100 40 Z" fill="#C49556" />
			<path d="M88 62 C 96 66, 104 66, 112 62 M86 80 C 95 85, 105 85, 114 80 M88 98 C 96 103, 104 103, 112 98 M93 114 C 97 117, 103 117, 107 114" stroke="#675032" stroke-width="1.4" fill="none" opacity="0.6" />
		</g>

		<!-- 2. opening -->
		<g class="sway" style="transform-origin: 300px 26px; animation-delay: -2s;">
			<path d="M300 26 V44" stroke="#675032" stroke-width="1.5" />
			<path d="M300 44 C 282 56, 282 92, 290 116 L300 104 L310 116 C 318 92, 318 56, 300 44 Z" fill="#C49556" />
			<path d="M292 64 C 297 67, 303 67, 308 64 M289 82 C 296 86, 304 86, 311 82" stroke="#675032" stroke-width="1.4" fill="none" opacity="0.6" />
			<path class="peek" d="M298 104 C 286 116, 274 130, 282 140 C 290 146, 296 128, 299 112 Z M302 104 C 314 116, 326 130, 318 140 C 310 146, 304 128, 301 112 Z" fill="#BE5E4F" opacity="0.85" />
		</g>

		<!-- 3. butterfly -->
		<g class="fly">
			<g transform="translate(470 40) scale(1.6)">
				<g class="wing" style="transform-origin: 32px 32px;">
					<path d="M31 30 C 20 8, 2 10, 6 26 C 9 36, 22 36, 31 33 Z" fill="#BE5E4F" opacity="0.9" />
					<path d="M31 35 C 22 38, 10 46, 16 54 C 21 59, 28 50, 31 39 Z" fill="#765E85" opacity="0.85" />
					<path d="M33 30 C 44 8, 62 10, 58 26 C 55 36, 42 36, 33 33 Z" fill="#BE5E4F" opacity="0.9" />
					<path d="M33 35 C 42 38, 54 46, 48 54 C 43 59, 36 50, 33 39 Z" fill="#765E85" opacity="0.85" />
				</g>
				<path d="M32 24 L32 44" stroke="#675032" stroke-width="2.2" stroke-linecap="round" />
				<path d="M32 24 C 30 18, 27 15, 25 14 M32 24 C 34 18, 37 15, 39 14" stroke="#675032" stroke-width="1.2" fill="none" stroke-linecap="round" />
			</g>
		</g>

		<!-- the path between stages -->
		<path d="M130 160 C 200 180, 240 180, 280 160 M330 160 C 380 180, 430 175, 480 150" stroke="#765E85" stroke-width="1.6" stroke-dasharray="4 7" fill="none" opacity="0.6" />
	</svg>
	<div class="grid grid-cols-3 text-center -mt-2">
		{#each labels as l}
			<p class="text-sm font-semibold uppercase tracking-wider text-earth-primary">{l}</p>
		{/each}
	</div>
</div>

<style>
	.sway {
		animation: sway 5s ease-in-out infinite alternate;
	}
	.peek {
		animation: peek 3s ease-in-out infinite alternate;
		transform-origin: 300px 110px;
	}
	.wing {
		animation: flap 0.9s ease-in-out infinite alternate;
	}
	.fly {
		animation: fly 7s ease-in-out infinite alternate;
	}
	@keyframes sway {
		from { transform: rotate(-3deg); }
		to { transform: rotate(3deg); }
	}
	@keyframes peek {
		from { transform: scale(0.9); }
		to { transform: scale(1.08); }
	}
	@keyframes flap {
		from { transform: scaleX(1); }
		to { transform: scaleX(0.4); }
	}
	@keyframes fly {
		0% { transform: translate(0, 0) rotate(-6deg); }
		50% { transform: translate(-10px, -14px) rotate(4deg); }
		100% { transform: translate(14px, -4px) rotate(-2deg); }
	}
	@media (prefers-reduced-motion: reduce) {
		.sway, .peek, .wing, .fly {
			animation: none;
		}
	}
</style>
