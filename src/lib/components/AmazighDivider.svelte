<script lang="ts">
	// A divider with an Amazigh symbol at the centre and a woven pattern on each side.
	import AmazighSymbol from './AmazighSymbol.svelte';

	let {
		color = '#675032',
		symbol = 'yaz',
		pattern = 'diamonds',
		class: className = ''
	}: {
		color?: string;
		symbol?: 'yaz' | 'eye' | 'palm' | 'fibula' | 'water' | 'star';
		pattern?: 'diamonds' | 'zigzag' | 'triangles';
		class?: string;
	} = $props();

	const zigzag = 'M0 11 ' + Array.from({ length: 14 }, (_, i) => `L${i * 10 + 5} 3 L${i * 10 + 10} 11`).join(' ');
</script>

{#snippet side()}
	<svg width="140" height="14" viewBox="0 0 140 14" class="hidden sm:block" fill="none" stroke={color} stroke-width="1.4">
		{#if pattern === 'zigzag'}
			<path d={zigzag} />
		{:else if pattern === 'triangles'}
			{#each Array(7) as _, i}
				<path d="M{i * 20 + 3} 12 L{i * 20 + 10} 2 L{i * 20 + 17} 12 Z" />
			{/each}
		{:else}
			{#each Array(7) as _, i}
				<path d="M{i * 20 + 4} 7 L{i * 20 + 10} 1 L{i * 20 + 16} 7 L{i * 20 + 10} 13 Z" />
				<circle cx={i * 20 + 10} cy="7" r="1.4" fill={color} stroke="none" />
			{/each}
		{/if}
	</svg>
{/snippet}

<div class="flex items-center justify-center gap-4 {className}" aria-hidden="true">
	{@render side()}
	<AmazighSymbol name={symbol} {color} size={38} />
	{@render side()}
</div>
