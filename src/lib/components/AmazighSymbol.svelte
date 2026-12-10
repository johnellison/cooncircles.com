<script lang="ts">
	// Amazigh symbols drawn from the shared vocabulary of weaving, tattoo and jewellery.
	// yaz: the free human (ⵣ) · eye: the protective diamond · palm: the tree of life
	// fibula: the tizerzai brooch · water: the zigzag of running water · star: the four directions
	type Name = 'yaz' | 'eye' | 'palm' | 'fibula' | 'water' | 'star';
	let {
		name = 'yaz',
		color = '#675032',
		size = 40,
		class: className = ''
	}: { name?: Name; color?: string; size?: number; class?: string } = $props();
</script>

<svg viewBox="0 0 40 40" width={size} height={size} class={className} aria-hidden="true" fill="none" stroke={color} stroke-width="2.4" stroke-linecap="round" stroke-linejoin="round">
	{#if name === 'yaz'}
		<path d="M20 3 V37 M8 5 C 11 13, 15 15, 20 15 C 25 15, 29 13, 32 5 M8 35 C 11 27, 15 25, 20 25 C 25 25, 29 27, 32 35" />
	{:else if name === 'eye'}
		<path d="M20 4 L35 20 L20 36 L5 20 Z" />
		<path d="M20 12 L28 20 L20 28 L12 20 Z" />
		<circle cx="20" cy="20" r="2" fill={color} stroke="none" />
	{:else if name === 'palm'}
		<path d="M20 4 V37 M20 10 L12 16 M20 10 L28 16 M20 18 L11 25 M20 18 L29 25 M20 26 L12 32 M20 26 L28 32" />
	{:else if name === 'fibula'}
		<circle cx="20" cy="9" r="4.5" />
		<path d="M20 14 L33 35 H7 Z" />
		<path d="M14 28 H26" />
		<circle cx="20" cy="30" r="1.6" fill={color} stroke="none" />
	{:else if name === 'water'}
		<path d="M3 14 L9 8 L15 14 L21 8 L27 14 L33 8 L37 12 M3 28 L9 22 L15 28 L21 22 L27 28 L33 22 L37 26" />
	{:else if name === 'star'}
		<path d="M20 4 V36 M4 20 H36" />
		<path d="M20 4 L24 8 L20 12 L16 8 Z M20 28 L24 32 L20 36 L16 32 Z M4 20 L8 16 L12 20 L8 24 Z M28 20 L32 16 L36 20 L32 24 Z" />
		<circle cx="20" cy="20" r="3" />
	{/if}
</svg>
