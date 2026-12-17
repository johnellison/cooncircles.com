<script lang="ts">
	import { Button } from '$lib/components/ui/button';
	import { Card, CardContent } from '$lib/components/ui/card';
	import AnimateOnScroll from '$lib/components/AnimateOnScroll.svelte';
	import Butterfly from '$lib/components/Butterfly.svelte';
	import AmazighDivider from '$lib/components/AmazighDivider.svelte';
	import AmazighSymbol from '$lib/components/AmazighSymbol.svelte';
	import Metamorphosis from '$lib/components/Metamorphosis.svelte';
	import Ripple from '$lib/components/Ripple.svelte';

	const bookingUrl = 'https://calendly.com/fatma-ghedira/30min';

	const whoTiles = [
		{ label: 'Founders', color: 'bg-fire' },
		{ label: 'Executives', color: 'bg-water' },
		{ label: 'Women running businesses and family businesses', color: 'bg-air' },
		{ label: 'Women organising movements', color: 'bg-spirit' }
	];

	const painPoints = [
		{
			title: "I'm exhausted, and I keep going anyway.",
			body: "From the outside I look fine. Inside I'm running on empty."
		},
		{
			title: 'Everything lands on me.',
			body: 'I built a team, and still every decision and every crisis ends up on my desk.'
		},
		{
			title: "I can't say no without feeling guilty.",
			body: 'So I say yes, and then I carry the resentment.'
		},
		{
			title: "I'm either too much or not enough.",
			body: 'Too direct, too soft, too emotional, too ambitious. I spend so much energy on how I come across.'
		},
		{
			title: 'I do the work nobody sees.',
			body: "I'm the one who notices who is struggling and holds the team together. It never shows up in the numbers."
		},
		{
			title: 'I want to grow, without leaving my people behind.',
			body: 'My ambition pulls me forward. My family and the people who count on me pull me back.'
		}
	];

	const sessionLines = [
		{ text: 'When there is no process, the boundaries are all over the place.', color: 'bg-fire' },
		{ text: 'This is not a people problem. It is a systems problem.', color: 'bg-spirit' },
		{ text: 'You are not just running a business, you are building people.', color: 'bg-water' }
	];

	// Three circles that overlap: the ecosystem a woman leader grows around herself.
	const circles = [
		{ label: 'You', body: 'The mission comes from you: your values, your vision, your authority. When you are rooted, everything you build has a centre.', color: '#BE5E4F', dot: 'bg-fire' },
		{ label: 'Relationships', body: 'The people who carry the mission with you, and who hold you too. Trust, honest conversations, repair.', color: '#6DAAC9', dot: 'bg-water' },
		{ label: 'Structure', body: 'What you create to hold the relationships and the mission: roles, decisions, rhythms, skills. So care keeps going when you are not in the room.', color: '#C49556', dot: 'bg-air' }
	];

	// Organisational development, alongside the coaching.
	const odWork = [
		'Role descriptions, so everyone knows what is theirs',
		'A leadership structure you can rely on',
		'How decisions are made, shared and followed up',
		'Coaching for your managers, so they can carry more',
		'Team sessions when the relationships need repair'
	];

	const journey = [
		{
			step: 'Chemistry call',
			when: 'Free, 30 minutes',
			body: 'We feel into the chemistry and start talking about your intentions.',
			color: 'bg-water'
		},
		{
			step: 'We choose the rhythm',
			when: 'Before we start',
			body: 'Every week or every two weeks, in person in Bali or online.',
			color: 'bg-air'
		},
		{
			step: 'Your goals',
			when: 'First session',
			body: 'We set the goals for our six months together.',
			color: 'bg-fire'
		},
		{
			step: 'Our sessions',
			when: 'Every session',
			body: 'Led by you and what is alive for you that day. After each one you receive a summary and your action steps.',
			color: 'bg-spirit'
		},
		{
			step: 'Progress report',
			when: 'Three months',
			body: 'Where you are against your goals. We review it together.',
			color: 'bg-water'
		},
		{
			step: 'Final report',
			when: 'Six months',
			body: 'What changed, what is still open, and whether we continue.',
			color: 'bg-earth-primary'
		}
	];

	// A session, through the four movements. One example runs through all four.
	const movements = [
		{
			word: 'Acknowledge',
			question: 'Where am I now?',
			color: 'text-water',
			border: 'border-water',
			example:
				'You arrive straight from a hard conversation with your brother about the business. Before we talk about it, we notice where it is sitting in you. The tight jaw. The breath you stopped taking.'
		},
		{
			word: 'Reflect',
			question: 'What is this showing me?',
			color: 'text-spirit',
			border: 'border-spirit',
			example:
				'It is not only about today. It is the third time this month an "urgent" problem landed on you at the last minute. We look at the pattern, and at what keeps it going.'
		},
		{
			word: 'Intend',
			question: 'What do I want to stand for here?',
			color: 'text-air',
			border: 'border-air',
			example:
				'You decide what is yours to carry and what is not. Maybe it is this: my managers own their decisions, and I stop rescuing them.'
		},
		{
			word: 'Practise',
			question: 'What will I do differently?',
			color: 'text-fire',
			border: 'border-fire',
			example:
				'One small thing before we meet again. The next time the urgent call comes, you ask who on the team can take it. Then we look together at what happened.'
		}
	];

	const workPhotos = [
		{ src: '/coaching/work/workshop-table.jpg', alt: 'A workshop around a long wooden table' },
		{ src: '/hero-workshop.jpg', alt: 'A women’s circle under a shaded terrace' },
		{ src: '/coaching/yellow.jpg', alt: 'Fatma in a yellow and red striped dress' },
		{ src: '/coaching/women-walking.jpg', alt: 'Fatma walking arm in arm with two women' }
	];

	// Featured testimonials, with photos in /static/testimonials/.
	const featured = [
		{
			name: 'Hayfa Sdiri',
			role: 'Chief Impact Officer, Rivet',
			photo: '/testimonials/hayfa-sdiri.webp',
			quote:
				"Fatma has the gift of curating spaces that feel like home. She guides you back to yourself, with glimpses of who you're meant to be. I've had the ultimate pleasure of witnessing her work this magic in one-on-one and group settings, virtually and in real life. She brings wisdom beyond her years, borrowed across time and space, and effortlessly weaves it into the present."
		},
		{
			name: 'Soumeya Rachedi',
			role: 'CEO, NXT Evolution',
			photo: '/testimonials/soumeya.jpeg',
			quote:
				"Working with Fatma is honestly incredible. She brings so much to the table: depth of knowledge, sharp insight, creative thinking, and a kind of intuitive leadership that's rare to find. There's something about the way she works that feels both grounded and elevated. I've learned so much just by being in the room with her."
		},
		{
			name: 'Meredith Haberfeld',
			role: 'Founder CEO, ThinkHuman',
			photo: '/testimonials/meredith-haberfeld.webp',
			quote:
				'Fatma has given so much to ThinkHuman over these past 7 years, with integrity, wisdom, and a heart that sees the sacred in every moment. She builds deep relationships and brings fierce creativity and devotion to everything she touches.'
		}
	];

	// Shorter words from collaborators. Add new ones here.
	const voices = [
		{
			name: 'Teila',
			role: 'Team collaborator',
			quote:
				"Thanks for bringing so much heart, authenticity, directness, emotion, and candor to everything that you do. These brilliant things have impacted how I show up in other areas of life."
		},
		{
			name: 'Hakemia',
			role: 'CEO, Divinely Powered',
			quote:
				'Your presence has been a guiding light, rooted in justice, belonging, and quiet strength. Thank you for creating space, opening doors, and walking boldly in your divine power. Your impact is lasting.'
		},
		{
			name: 'Pam',
			role: 'Peer facilitator',
			quote: 'Thank you for always being so genuine and creating space for connection and intentionality in everything you do.'
		},
		{
			name: 'Participant',
			role: 'Awaken Your Inner Sea retreat',
			quote:
				'In the midst of all the world\'s chaos, this retreat felt like a much-needed oasis. Thank you for guiding me deeper into self-discovery, universal alignment, and a sense of profound community.'
		}
	];

	const essays = [
		{
			title: 'On Partnership',
			line: 'Connection as the smallest and most important ingredient of how we relate.',
			url: 'https://fatmaghedira.substack.com/p/on-partnership'
		},
		{
			title: 'The Taste of a World We’ve Lost',
			line: 'On the courtyards that once held us, and what could hold us now.',
			url: 'https://fatmaghedira.substack.com/p/the-taste-of-a-world-weve-lost'
		},
		{
			title: 'What Last Night’s Dream Taught Me About My Work',
			line: 'On invisible work, stewardship, and the difference between care and structure.',
			url: 'https://fatmaghedira.substack.com/p/what-last-nights-dream-taught-me'
		},
		{
			title: 'Intent Doesn’t Protect Anyone',
			line: 'The moral crisis hiding inside well-meaning people, and what it asks of leaders.',
			url: 'https://fatmaghedira.substack.com/p/intent-doesnt-protect-anyone'
		}
	];
</script>

<svelte:head>
	<title>Coaching for Women Leaders - Coon</title>
	<meta
		name="description"
		content="Coaching for women who build and lead: founders, executives, women running businesses and family businesses, women organising movements. With Fatma Ghedira, in Bali or online."
	/>
</svelte:head>

{#snippet invite(line: string, accent: string, sub: string, label: string, bg: string, accentColor: string)}
	<section class="relative overflow-hidden py-24 {bg} text-white">
		<Butterfly class="top-8 right-[12%]" color="#f8f2e8" size={30} duration={16} />
		<Butterfly class="bottom-10 left-[10%]" color="#f8f2e8" size={16} duration={20} delay={3} />
		<div class="container mx-auto px-4 md:px-6 max-w-4xl text-center relative z-10">
			<p class="text-4xl md:text-5xl lg:text-6xl font-heading font-bold leading-tight mb-6">
				{line} <span class={accentColor}>{accent}</span>
			</p>
			<p class="text-xl md:text-2xl text-white/90 mb-10">{sub}</p>
			<a href={bookingUrl} target="_blank" rel="noopener" class="cta cta-light">{label} <span aria-hidden="true">→</span></a>
		</div>
	</section>
{/snippet}

<!-- Hero -->
<section class="relative overflow-hidden py-28 bg-earth-primary text-white">
	<Butterfly class="top-16 left-[8%]" color="#C49556" size={56} duration={22} />
	<Butterfly class="bottom-24 left-[40%]" color="#6DAAC9" size={26} duration={26} delay={3} />
	<Butterfly class="top-1/3 left-[55%]" color="#BE5E4F" size={16} duration={15} delay={5} />
	<div class="container mx-auto px-4 md:px-6 relative z-10">
		<div class="grid grid-cols-1 lg:grid-cols-5 gap-12 items-center">
			<div class="lg:col-span-3">
				<p class="text-sm text-air font-semibold mb-4 uppercase tracking-wider">Coaching and organisational development for women who build and lead</p>
				<h1 class="text-4xl md:text-6xl font-bold mb-8 text-white leading-tight">Leadership starts with you. It lives in how you relate and what you create.</h1>
				<p class="text-lg md:text-xl text-white/90 mb-4 leading-relaxed">
					You lead a company, a team, a family business, a movement. And you carry so much more than your job
					description.
				</p>
				<p class="text-lg text-white/75 mb-10 leading-relaxed">
					My work is a space for all of it: you, the people around you, and the ecosystem you need to thrive.
				</p>
				<div class="flex flex-wrap gap-4">
					<a href={bookingUrl} target="_blank" rel="noopener" class="cta cta-light">Start with a chemistry call <span aria-hidden="true">→</span></a>
					<a href="#how" class="inline-flex items-center px-6 py-3 rounded-md border border-white/40 text-white hover:bg-white/10 transition-colors">
						How we work together
					</a>
				</div>
			</div>
			<div class="lg:col-span-2 relative">
				<div class="absolute -top-4 -left-4 w-full h-full rounded-lg bg-fire/70 rotate-[-3deg]"></div>
				<img src="/coaching/garden.jpg" alt="Fatma standing against a wall of bougainvillea" class="photo-grade relative rounded-lg shadow-2xl w-full max-w-md mx-auto object-cover aspect-[2/3]" />
			</div>
		</div>
	</div>
</section>

<!-- Who -->
<section class="relative py-16 bg-cream overflow-hidden">
	<AmazighSymbol name="star" color="#C49556" size={64} class="absolute -left-4 top-6 opacity-30 hidden md:block" />
	<AmazighSymbol name="palm" color="#765E85" size={64} class="absolute right-6 bottom-4 opacity-30 hidden md:block" />
	<div class="container mx-auto px-4 md:px-6 text-center">
		<p class="text-xl md:text-2xl font-heading text-foreground mb-8">For women who are building and leading.</p>
		<div class="flex flex-wrap justify-center gap-4">
			{#each whoTiles as t}
				<span class="inline-flex items-center gap-3 rounded-full bg-white px-6 py-3 shadow-sm text-foreground font-medium">
					<span class="w-3 h-3 rounded-full {t.color}"></span>{t.label}
				</span>
			{/each}
		</div>
	</div>
</section>

<!-- Why women come to me -->
<section class="relative overflow-hidden py-28 bg-water/15">
	<Butterfly class="top-10 right-[10%]" color="#765E85" size={20} duration={17} delay={1} />
	<div class="container mx-auto px-4 md:px-6">
		<div class="grid grid-cols-1 lg:grid-cols-12 gap-10 items-center mb-16">
			<div class="lg:col-span-7">
				<h2 class="text-3xl md:text-5xl font-bold mb-6 text-foreground">Why women come to me</h2>
				<p class="text-xl text-muted-foreground leading-relaxed">
					Most of the women I work with are carrying so much, and running out.
				</p>
			</div>
			<div class="lg:col-span-5">
				<div class="rounded-3xl bg-water text-white p-8 md:p-10 shadow-lg">
					<p class="font-heading font-bold leading-none text-7xl md:text-8xl mb-4">6 <span class="text-4xl md:text-5xl align-middle">in</span> 10</p>
					<p class="text-xl leading-snug mb-4">women in senior roles say they often feel burned out.</p>
					<p class="text-xs text-white/80">Women in the Workplace 2025, McKinsey and LeanIn.Org</p>
				</div>
			</div>
		</div>

		<div class="grid grid-cols-1 lg:grid-cols-12 gap-8 items-stretch">
			<div class="lg:col-span-4">
				<img src="/coaching/water.jpg" alt="Fatma in the water, eyes just above the surface" class="photo-grade rounded-2xl shadow-xl w-full h-full min-h-80 object-cover" />
			</div>
			<div class="lg:col-span-8 grid grid-cols-1 md:grid-cols-2 gap-6">
				{#each painPoints as point, i}
					<AnimateOnScroll delay={(i % 2) * 0.12}>
						<div class="h-full rounded-2xl bg-white p-7 shadow-sm border-l-4 {['border-water', 'border-fire', 'border-air', 'border-spirit'][i % 4]}">
							<h3 class="text-xl font-bold mb-3 text-foreground">“{point.title}”</h3>
							<p class="text-muted-foreground leading-relaxed">{point.body}</p>
						</div>
					</AnimateOnScroll>
				{/each}
			</div>
		</div>
	</div>
</section>

{@render invite(
	'You were not meant to carry it all alone.',
	'Come with me.',
	'This is your time to become the leader, and the woman, you already know you can be.',
	'Start your journey now',
	'bg-water',
	'text-spirit'
)}

<!-- From everything on me to an ecosystem -->
<section class="relative overflow-hidden py-28 bg-cream">
	<AmazighSymbol name="water" color="#6DAAC9" size={70} class="absolute left-4 top-10 opacity-30 hidden md:block" />
	<div class="container mx-auto px-4 md:px-6">
		<div class="flex flex-wrap items-center justify-center gap-4 mb-10 text-center">
			<span class="rounded-full bg-white px-5 py-2 text-muted-foreground line-through decoration-fire/70 decoration-2">"Everything is on me"</span>
			<span class="text-2xl text-fire font-heading">→</span>
			<span class="rounded-full bg-earth-primary text-white px-5 py-2 font-semibold">"I feel supported in the long run"</span>
		</div>
		<div class="grid grid-cols-1 lg:grid-cols-2 gap-14 items-center max-w-6xl mx-auto">
			<div>
				<h2 class="text-3xl md:text-4xl font-bold mb-6 text-foreground">From "everything is on me" to an ecosystem that supports you</h2>
				<p class="text-lg text-muted-foreground mb-6 leading-relaxed">
					"I'm burning out. Everything is on me." This is where so many women leaders are when they come to me. To be able to
					thrive, you don't need to carry more. You need three circles that hold each other:
				</p>
				<p class="text-xl font-heading text-foreground mb-8 leading-relaxed border-l-4 border-fire pl-5">
					Not more on you. An ecosystem around you.
				</p>
				<div class="space-y-5 mb-8">
					{#each circles as c}
						<div>
							<p class="flex items-center gap-2 font-heading font-bold text-lg text-foreground mb-1"><span class="w-3 h-3 rounded-full {c.dot}"></span>{c.label}</p>
							<p class="text-muted-foreground leading-relaxed">{c.body}</p>
						</div>
					{/each}
				</div>
				<p class="text-lg text-foreground leading-relaxed">
					Each one feeds the others. When the structure holds, the relationships can breathe. When the relationships are
					alive, you are given back to yourself. That is a regenerative ecosystem: it gives back the energy it takes.
				</p>
			</div>
			<div aria-hidden="true">
				<svg viewBox="0 0 440 420" class="w-full h-auto max-w-lg mx-auto">
					<g class="breathe" style="mix-blend-mode:multiply">
						<circle cx="220" cy="150" r="122" fill="#BE5E4F" opacity="0.55" />
						<circle cx="150" cy="268" r="122" fill="#6DAAC9" opacity="0.55" />
						<circle cx="290" cy="268" r="122" fill="#C49556" opacity="0.55" />
					</g>
					<text x="220" y="92" text-anchor="middle" fill="#ffffff" font-size="22" font-weight="700" font-family="var(--font-heading, serif)">You</text>
					<text x="100" y="318" text-anchor="middle" fill="#ffffff" font-size="18" font-weight="700" font-family="var(--font-heading, serif)">Relationships</text>
					<text x="340" y="318" text-anchor="middle" fill="#ffffff" font-size="18" font-weight="700" font-family="var(--font-heading, serif)">Structure</text>
					<text x="158" y="196" text-anchor="middle" fill="#ffffff" font-size="13" font-style="italic">trust</text>
					<text x="282" y="196" text-anchor="middle" fill="#ffffff" font-size="13" font-style="italic">mission</text>
					<text x="220" y="312" text-anchor="middle" fill="#ffffff" font-size="13" font-style="italic">care that lasts</text>
					<circle cx="220" cy="230" r="30" fill="#f8f2e8" />
					<text x="220" y="234" text-anchor="middle" fill="#675032" font-size="11" font-weight="700">ecosystem</text>
				</svg>
			</div>
		</div>
	</div>
</section>

<AmazighDivider class="py-12 bg-background" color="#BE5E4F" symbol="yaz" pattern="diamonds" />

<!-- Business -->
<section class="py-24 bg-background">
	<div class="container mx-auto px-4 md:px-6">
		<div class="grid grid-cols-1 lg:grid-cols-2 gap-16 items-start">
			<div>
				<p class="text-sm text-fire font-semibold mb-4 uppercase tracking-wider">Relational leadership</p>
				<h2 class="text-3xl md:text-4xl font-bold mb-8 text-foreground">How you relate becomes how your business runs</h2>
				<p class="text-lg text-muted-foreground mb-6 leading-relaxed">
					Your business is built on how you relate. Who you hire, and why. Who you decide to invest in as a leader, and
					who you keep rescuing. Who gets to tell you the truth.
				</p>
				<p class="text-lg text-muted-foreground mb-6 leading-relaxed">
					Every one of these choices becomes a process, and every process becomes your culture.
				</p>
				<p class="text-lg text-foreground mb-10 leading-relaxed">
					So when something keeps breaking, I don't only look at the people. I look at what you built, and how you built
					it.
				</p>
				<div class="grid grid-cols-1 sm:grid-cols-3 gap-4">
					{#each sessionLines as s}
						<div class="rounded-2xl {s.color} text-white p-5 shadow-md">
							<p class="text-3xl font-heading leading-none mb-2 opacity-70">“</p>
							<p class="font-heading text-lg leading-snug">{s.text}</p>
						</div>
					{/each}
				</div>
			</div>
			<div class="relative">
				<div class="absolute -bottom-4 -right-4 w-full h-full rounded-2xl bg-air/40 rotate-[2deg]"></div>
				<div class="relative rounded-2xl bg-white shadow-lg overflow-hidden">
					<div class="bg-cream px-8 md:px-10 py-6 flex items-center gap-5">
						<div class="shrink-0 w-20 h-20 rounded-full bg-fire/90 flex items-end justify-center overflow-hidden" aria-hidden="true">
							<svg viewBox="0 0 80 80" class="w-20 h-20">
								<path d="M40 18 C 28 18, 22 28, 24 40 C 25 48, 22 54, 18 58 C 26 60, 32 56, 34 52 L46 52 C 48 56, 54 60, 62 58 C 58 54, 55 48, 56 40 C 58 28, 52 18, 40 18 Z" fill="#675032" />
								<circle cx="40" cy="38" r="11" fill="#f1d9bf" />
								<path d="M16 80 C 18 64, 28 56, 40 56 C 52 56, 62 64, 64 80 Z" fill="#f8f2e8" />
							</svg>
						</div>
						<div>
							<p class="text-xs text-fire font-semibold uppercase tracking-wider mb-1">Client story</p>
							<p class="text-xl font-bold text-foreground leading-snug">A woman CEO leading a growing business</p>
							<div class="flex flex-wrap gap-2 mt-2">
								<span class="text-xs rounded-full bg-white px-3 py-1 text-muted-foreground">Coaching + organisational development</span>
								<span class="text-xs rounded-full bg-white px-3 py-1 text-muted-foreground">One year</span>
							</div>
						</div>
					</div>
					<div class="p-8 md:p-10">
						<p class="text-sm text-muted-foreground font-semibold mb-4 uppercase tracking-wider">What changed for her</p>
						<ul class="space-y-4 text-muted-foreground leading-relaxed">
							<li class="flex gap-3"><span class="text-fire font-bold">✦</span><span>She set clear boundaries with the people closest to her on the team, and said no to the "urgent" meeting that was not urgent.</span></li>
							<li class="flex gap-3"><span class="text-fire font-bold">✦</span><span>She stopped stepping in herself every time a team failed to organise, and handed it back to her managers.</span></li>
							<li class="flex gap-3"><span class="text-fire font-bold">✦</span><span>We wrote clear role descriptions for the leadership, so everyone knew what was theirs to carry.</span></li>
							<li class="flex gap-3"><span class="text-fire font-bold">✦</span><span>She stepped into her authority. She stopped waiting for permission and made the decisions that were hers to make.</span></li>
							<li class="flex gap-3"><span class="text-fire font-bold">✦</span><span>She built a leadership group she can actually rely on, and chose a new role for herself.</span></li>
						</ul>
						<p class="mt-6 text-sm italic text-muted-foreground border-l-2 border-fire pl-4">
							Stepping into our authority is one of the things that holds women back the most. It is often where our work
							begins.
						</p>
					</div>
				</div>
			</div>
		</div>
	</div>
</section>

<!-- Organisational development -->
<section class="relative overflow-hidden py-24 bg-sage/40">
	<div class="container mx-auto px-4 md:px-6">
		<div class="grid grid-cols-1 lg:grid-cols-2 gap-14 items-center max-w-6xl mx-auto">
			<div class="relative order-2 lg:order-1">
				<div class="absolute -top-4 -left-4 w-full h-full rounded-2xl bg-water/50 rotate-[-2deg]"></div>
				<img src="/coaching/work/workshop-circle.jpg" alt="Fatma laughing with a team standing in a circle" class="photo-grade relative rounded-2xl shadow-xl w-full object-cover aspect-[3/2]" />
			</div>
			<div class="order-1 lg:order-2">
				<p class="text-sm text-water font-semibold mb-4 uppercase tracking-wider">Organisational development</p>
				<h2 class="text-3xl md:text-4xl font-bold mb-6 text-foreground">The structures that hold your growth</h2>
				<p class="text-lg text-muted-foreground mb-6 leading-relaxed">
					When you grow as a human and as a leader, the systems around you need to grow too. Otherwise everything comes
					back to you. So alongside our coaching, we build the human systems that support you, your people and the
					business:
				</p>
				<ul class="space-y-3 mb-8">
					{#each odWork as item, i}
						<li class="flex items-start gap-3 text-foreground">
							<AmazighSymbol name="eye" color={['#BE5E4F', '#6DAAC9', '#C49556', '#765E85', '#675032'][i]} size={22} class="shrink-0 mt-0.5" />
							<span>{item}</span>
						</li>
					{/each}
				</ul>
			</div>
		</div>
	</div>
</section>

{@render invite(
	'Stop holding everything up.',
	'Build what holds you.',
	'You, your people and your business, growing together. We build it with you.',
	'Build my ecosystem',
	'bg-fire',
	'text-air'
)}

<!-- One leader at a time -->
<section class="relative overflow-hidden py-28 bg-spirit text-white">
	<Butterfly class="top-20 right-[12%]" color="#D5E6D3" size={36} duration={20} delay={1} />
	<Butterfly class="bottom-32 left-[6%]" color="#C49556" size={18} duration={16} delay={4} />
	<div class="container mx-auto px-4 md:px-6 relative z-10">
		<div class="grid grid-cols-1 lg:grid-cols-5 gap-12 items-center">
			<div class="lg:col-span-3">
				<h2 class="text-4xl md:text-5xl font-bold mb-8 text-white">The world can change one leader at a time.</h2>
				<p class="text-lg text-white/85 mb-6 leading-relaxed">
					I see it right now. Leaders who have integrity with their values and are committed to doing good work are
					making incredible change. Not alone. It is in the people they hire, and in the way they develop support around
					them. That is how big things happen.
				</p>
				<p class="text-lg text-white/85 mb-6 leading-relaxed">
					It starts with you, and then your family and friends. That is how we are brought into the world, and where we
					learn how to relate. From there, the ecosystem you create ripples into your team, your company, your community
					and the world.
				</p>
			</div>
			<div class="lg:col-span-2">
				<Ripple class="max-w-md mx-auto" />
			</div>
		</div>

		<!-- Dreaming -->
		<div class="mt-24 max-w-5xl mx-auto text-center">
			<p class="text-2xl md:text-3xl font-heading text-white leading-snug mb-3">
				We are in the process of imagining and dreaming the kind of world we want to live in.
			</p>
			<p class="text-lg text-white/80">
				Women touch many circles and many systems. We are the glue in our societies.
			</p>
			<div class="mt-14 grid grid-cols-1 md:grid-cols-3 gap-6 text-left">
				<div class="rounded-3xl bg-white/10 border border-white/20 p-8">
					<p class="text-6xl md:text-7xl font-heading font-bold text-air leading-none mb-4">2.5×</p>
					<p class="text-white/90 leading-relaxed">Women spend 2.5 times as many hours as men on unpaid care and domestic work.</p>
				</div>
				<div class="rounded-3xl bg-white/10 border border-white/20 p-8">
					<p class="text-6xl md:text-7xl font-heading font-bold text-air leading-none mb-4"><span class="text-2xl align-top">up to </span>4.9×</p>
					<p class="text-white/90 leading-relaxed">In North Africa and Western Asia, it is up to 4.9 times as many hours.</p>
				</div>
				<div class="rounded-3xl bg-cream p-8">
					<p class="text-6xl md:text-7xl font-heading font-bold text-fire leading-none mb-4">5.8%</p>
					<p class="text-spirit leading-relaxed">Yet women hold only 5.8% of CEO positions in the world.</p>
				</div>
			</div>
			<p class="mt-8 text-xl md:text-2xl font-heading text-white">We hold everything together. It is time we also lead.</p>
			<p class="mt-3 text-xs text-white/60">Source: UN Women and UN DESA, Gender Snapshot 2026.</p>
		</div>

		<!-- The statement -->
		<div class="mt-24 max-w-4xl mx-auto text-center">
			<AmazighSymbol name="yaz" color="#C49556" size={48} class="mx-auto mb-8" />
			<p class="text-3xl md:text-5xl lg:text-6xl font-heading font-bold text-white leading-tight mb-8">
				I believe that in this next era, women wielding their power and authority for good
				<span class="text-air">will change the world.</span>
			</p>
			<p class="text-xl md:text-2xl text-white/90 mb-10">The world is asking for you to step into your power.</p>
			<a href={bookingUrl} target="_blank" rel="noopener" class="cta cta-light">Start your transformation <span aria-hidden="true">→</span></a>
		</div>
	</div>
</section>

<!-- How we work together -->
<section id="how" class="relative overflow-hidden py-28 bg-cream scroll-mt-16">
	<div class="container mx-auto px-4 md:px-6">
		<h2 class="text-3xl md:text-4xl font-bold text-center mb-4 text-foreground">How we work together</h2>
		<p class="text-lg text-muted-foreground text-center mb-10 max-w-2xl mx-auto">Usually six months. This is what it looks like.</p>

		<Metamorphosis class="max-w-3xl mx-auto mb-10" labels={['Where you begin', 'Three months', 'Six months']} />

		<div class="max-w-3xl mx-auto mb-20 rounded-3xl bg-white p-8 md:p-10 shadow-sm text-center">
			<p class="text-sm text-fire font-semibold mb-4 uppercase tracking-wider">Your transformation is calling</p>
			<p class="text-2xl md:text-4xl font-heading font-bold text-foreground leading-tight mb-6">
				The new version of you is ready to be born. Don't wait for the perfect moment.
			</p>
			<p class="text-lg text-muted-foreground leading-relaxed mb-8">
				Life is moving now. Let's birth the new version of you, as a human and as a leader.
			</p>
			<a href={bookingUrl} target="_blank" rel="noopener" class="cta cta-dark">Begin my transformation now <span aria-hidden="true">→</span></a>
		</div>

		<div class="relative max-w-6xl mx-auto">
			<div class="hidden lg:block absolute top-6 left-[8%] right-[8%] h-1 rounded-full bg-gradient-to-r from-water via-spirit to-fire opacity-40"></div>
			<ol class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-6 gap-8 relative">
				{#each journey as j, i}
					<AnimateOnScroll delay={i * 0.12}>
						<li class="text-center">
							<div class="mx-auto mb-4 w-12 h-12 rounded-full {j.color} text-white flex items-center justify-center font-heading text-xl font-bold shadow-md">{i + 1}</div>
							<p class="text-xs font-semibold uppercase tracking-wider text-muted-foreground mb-1">{j.when}</p>
							<h3 class="text-lg font-bold mb-2 text-foreground">{j.step}</h3>
							<p class="text-sm text-muted-foreground leading-relaxed">{j.body}</p>
						</li>
					</AnimateOnScroll>
				{/each}
			</ol>
		</div>

		<div class="mt-24 max-w-6xl mx-auto">
			<h3 class="text-2xl md:text-4xl font-bold text-center mb-4 text-foreground">What would a session look like?</h3>
			<p class="text-lg text-muted-foreground text-center mb-12 max-w-3xl mx-auto leading-relaxed">
				Every session starts from what is alive for you that day. Something that happened this week is often showing us
				a pattern. We work with both, and with what your body is telling you, not only your thinking.
			</p>
			<div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-6">
				{#each movements as m, i}
					<AnimateOnScroll delay={i * 0.12}>
						<div class="h-full rounded-2xl bg-white p-7 shadow-sm border-t-4 {m.border}">
							<p class="font-heading text-3xl font-bold mb-1 {m.color}">{m.word}</p>
							<p class="text-foreground font-semibold mb-4">{m.question}</p>
							<p class="text-muted-foreground leading-relaxed">{m.example}</p>
						</div>
					</AnimateOnScroll>
				{/each}
			</div>
		</div>

		<div class="flex justify-center mt-14">
			<a href={bookingUrl} target="_blank" rel="noopener" class="cta cta-dark">Book a chemistry call <span aria-hidden="true">→</span></a>
		</div>
	</div>
</section>

<!-- Photo strip -->
<section class="py-16 bg-background overflow-hidden">
	<div class="flex justify-center items-center gap-5 px-4">
		<img src="/coaching/work/speaking-window.jpg" alt="Fatma speaking to a group in a New York office" class="photo-grade w-40 md:w-56 rounded-lg shadow-lg rotate-[-3deg] object-cover aspect-[2/3]" />
		<img src="/coaching/work/panel-inclusive-leadership.jpg" alt="Fatma moderating a panel on inclusive leadership and organisational empathy" class="photo-grade w-64 md:w-96 rounded-lg shadow-lg rotate-[2deg] object-cover aspect-[4/3] hidden sm:block" />
		<img src="/coaching/garden-full.jpg" alt="Fatma standing in front of a wall of bougainvillea" class="photo-grade w-40 md:w-56 rounded-lg shadow-lg rotate-[-2deg] object-cover aspect-[2/3] hidden md:block" />
		<img src="/coaching/work/speaking-event.jpg" alt="Fatma speaking at an evening event, holding up a vision collage" class="photo-grade w-40 md:w-56 rounded-lg shadow-lg rotate-[3deg] object-cover aspect-[2/3]" />
	</div>
</section>

<AmazighDivider class="py-10 bg-background" color="#C49556" symbol="fibula" pattern="triangles" />

<!-- About me -->
<section class="relative overflow-hidden py-24 bg-background">
	<Butterfly class="top-16 right-[8%]" color="#BE5E4F" size={24} duration={19} delay={2} />
	<div class="container mx-auto px-4 md:px-6">
		<div class="grid grid-cols-1 lg:grid-cols-5 gap-12 items-center max-w-6xl mx-auto">
			<div class="lg:col-span-2 relative">
				<div class="absolute -top-4 -right-4 w-full h-full rounded-2xl bg-spirit/60 rotate-[3deg]"></div>
				<img src="/hero-fatma.webp" alt="Fatma holding a frame drum in a tiled courtyard" class="photo-grade relative rounded-2xl shadow-xl w-full object-cover aspect-[4/5]" />
			</div>
			<div class="lg:col-span-3">
				<p class="text-sm text-fire font-semibold mb-4 uppercase tracking-wider">About me</p>
				<h2 class="text-3xl md:text-4xl font-bold mb-6 text-foreground">I'm Fatma.</h2>
				<p class="text-lg text-muted-foreground mb-5 leading-relaxed">
					I'm an organisational psychologist and executive coach. I hold two master's degrees: one in forensic
					psychology, and one in social-organisational psychology from Columbia University.
				</p>
				<p class="text-lg text-muted-foreground mb-5 leading-relaxed">
					For more than fifteen years I have worked where people are under pressure: psychiatric facilities, juvenile
					detention centres, prisons, refugee camps, and companies like Google, Snapchat and PwC. For seven years I
					coached leaders and teams with ThinkHuman, a women-led leadership development organisation.
				</p>
				<p class="text-lg text-muted-foreground mb-8 leading-relaxed">
					Today I live in Bali with my family. I coach women leaders, I support their organisations, I facilitate
					retreats and gatherings, and I am researching what it takes for systems of care to emerge, in families, companies and communities, and what
					allows them to grow.
				</p>
				<div class="grid grid-cols-2 sm:grid-cols-4 gap-4 mb-8">
					{#each workPhotos as p, i}
						<img src={p.src} alt={p.alt} class="photo-grade rounded-xl shadow-md w-full object-cover aspect-square {['rotate-[-2deg]', 'rotate-[1deg]', 'rotate-[-1deg]', 'rotate-[2deg]'][i]}" />
					{/each}
				</div>
				<a href="/about" class="text-earth-primary font-semibold hover:underline">Read my story →</a>
			</div>
		</div>
	</div>
</section>

<!-- Testimonials -->
<section class="py-28 bg-sage/40">
	<div class="container mx-auto px-4 md:px-6">
		<h2 class="text-3xl md:text-4xl font-bold text-center mb-12 text-foreground">In their words</h2>
		<div class="grid grid-cols-1 md:grid-cols-3 gap-8 mb-12">
			{#each featured as t}
				<Card class="p-6">
					<div class="flex items-center gap-4 mb-4">
						<img src={t.photo} alt={t.name} class="w-16 h-16 rounded-full object-cover" />
						<div>
							<p class="font-semibold text-foreground">{t.name}</p>
							<p class="text-sm text-muted-foreground">{t.role}</p>
						</div>
					</div>
					<CardContent class="p-0">
						<p class="text-muted-foreground italic leading-relaxed">"{t.quote}"</p>
					</CardContent>
				</Card>
			{/each}
		</div>
		<div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-6">
			{#each voices as v, i}
				<div class="rounded-lg bg-white p-6 border-t-4 {['border-fire', 'border-water', 'border-air', 'border-spirit'][i % 4]}">
					<p class="text-muted-foreground italic mb-4 leading-relaxed">"{v.quote}"</p>
					<p class="text-sm font-semibold text-foreground">{v.name}</p>
					<p class="text-xs text-muted-foreground">{v.role}</p>
				</div>
			{/each}
		</div>
	</div>
</section>

<AmazighDivider class="py-12 bg-background" color="#765E85" symbol="eye" pattern="zigzag" />

<!-- Writing -->
<section class="relative overflow-hidden pb-28 pt-8 bg-background">
	<Butterfly class="top-10 left-[6%]" color="#765E85" size={32} duration={24} delay={2} />
	<div class="container mx-auto px-4 md:px-6 relative z-10">
		<div class="grid grid-cols-1 lg:grid-cols-5 gap-12 max-w-6xl mx-auto items-start">
			<div class="lg:col-span-2 lg:sticky lg:top-24">
				<p class="text-sm text-spirit font-semibold mb-4 uppercase tracking-wider">What I'm writing about</p>
				<h2 class="text-3xl md:text-4xl font-bold mb-6 text-foreground">What holds us?</h2>
				<p class="text-lg text-muted-foreground mb-5 leading-relaxed">
					Forensic psychology taught me where people and systems break, and how good people become part of harm. Now I
					am studying the other side: what holds.
				</p>
				<p class="text-lg text-muted-foreground mb-5 leading-relaxed">
					What I keep seeing is that what happens inside one person and what happens in the world are not separate. The
					way we hold each other at home, at work and in our communities is the same thread at different sizes. Systems
					of care are born when we move between both: looking inward to understand ourselves, and outward to understand
					each other.
				</p>
				<p class="text-lg text-muted-foreground mb-5 leading-relaxed">
					That is what I mean by <em>Seeing Together</em>, and it is the name of my journal on Substack.
				</p>
				<a href="https://fatmaghedira.substack.com" target="_blank" rel="noopener" class="text-earth-primary font-semibold hover:underline">All essays in Seeing Together →</a>
			</div>
			<div class="lg:col-span-3 grid grid-cols-1 md:grid-cols-2 gap-6">
				{#each essays as e, i}
					<a href={e.url} target="_blank" rel="noopener" class="group block">
						<div class="h-full rounded-xl bg-white p-6 shadow-sm border-t-4 {['border-spirit', 'border-air', 'border-water', 'border-fire'][i % 4]} transition-shadow group-hover:shadow-lg">
							<h3 class="text-xl font-bold mb-2 text-foreground group-hover:text-fire transition-colors">{e.title}</h3>
							<p class="text-muted-foreground mb-4">{e.line}</p>
							<p class="text-sm font-semibold text-earth-primary">Read on Substack →</p>
						</div>
					</a>
				{/each}
			</div>
		</div>
	</div>
</section>

<!-- Closing CTA -->
<section class="relative overflow-hidden py-28 bg-fire text-white">
	<Butterfly class="top-12 left-[20%]" color="#f8f2e8" size={40} duration={18} />
	<Butterfly class="bottom-16 right-[18%]" color="#C49556" size={20} duration={14} delay={3} />
	<Butterfly class="top-1/2 right-[40%]" color="#f8f2e8" size={14} duration={21} delay={6} />
	<div class="container mx-auto px-4 md:px-6 text-center max-w-3xl relative z-10">
		<AmazighSymbol name="yaz" color="#f8f2e8" size={44} class="mx-auto mb-6 opacity-80" />
		<h2 class="text-3xl md:text-5xl font-bold mb-6 text-white">The time is <span class="text-air">NOW</span> to embody the new you.</h2>
		<p class="text-lg md:text-xl text-white/90 mb-4 leading-relaxed">
			Invest in yourself. Come with me through this journey. We're going to go there now.
		</p>
		<p class="text-white/80 mb-10">We start with a free 30-minute chemistry call. No preparation needed.</p>
		<a href={bookingUrl} target="_blank" rel="noopener" class="cta cta-light text-xl">Book your chemistry call <span aria-hidden="true">→</span></a>
	</div>
</section>

<style>
	/* A gentle darker grade on Fatma's photos. Adjust the numbers to taste. */
	:global(.photo-grade) {
		filter: brightness(0.88) contrast(1.06) saturate(0.95);
	}

	/* The three circles breathe slowly, like something alive. */
	.breathe circle {
		transform-box: fill-box;
		transform-origin: center;
		animation: breathe 6s ease-in-out infinite alternate;
	}
	.breathe circle:nth-child(2) { animation-delay: -2s; }
	.breathe circle:nth-child(3) { animation-delay: -4s; }
	@keyframes breathe {
		from { transform: scale(0.97); }
		to { transform: scale(1.03); }
	}
	@media (prefers-reduced-motion: reduce) {
		.breathe circle { animation: none; }
	}

	/* Calls to action: big pill buttons in the heading font, with a soft glowing pulse. */
	:global(.cta) {
		display: inline-flex;
		align-items: center;
		gap: 0.6rem;
		padding: 1.05rem 2.1rem;
		border-radius: 9999px;
		font-family: var(--font-heading, inherit);
		font-weight: 700;
		font-size: 1.15rem;
		letter-spacing: 0.02em;
		white-space: nowrap;
		box-shadow: 0 10px 28px -10px rgba(0, 0, 0, 0.45);
		transition: transform 200ms ease, box-shadow 200ms ease;
		animation: cta-pulse 2.8s ease-in-out infinite;
	}
	:global(.cta:hover) {
		transform: translateY(-2px) scale(1.03);
		box-shadow: 0 16px 34px -10px rgba(0, 0, 0, 0.5);
	}
	:global(.cta span) {
		transition: transform 200ms ease;
	}
	:global(.cta:hover span) {
		transform: translateX(4px);
	}
	:global(.cta-light) {
		background: #f8f2e8;
		color: #675032;
	}
	:global(.cta-dark) {
		background: #be5e4f;
		color: #ffffff;
	}
	@keyframes cta-pulse {
		0%, 100% { outline: 0 solid rgba(196, 149, 86, 0.5); outline-offset: 0; }
		50% { outline: 6px solid rgba(196, 149, 86, 0); outline-offset: 6px; }
	}
	@media (prefers-reduced-motion: reduce) {
		:global(.cta) {
			animation: none;
		}
	}
</style>
