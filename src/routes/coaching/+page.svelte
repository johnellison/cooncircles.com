<script lang="ts">
	import { Button } from '$lib/components/ui/button';
	import { Card, CardContent } from '$lib/components/ui/card';
	import AnimateOnScroll from '$lib/components/AnimateOnScroll.svelte';

	const bookingUrl = 'https://calendly.com/fatma-ghedira/30min';

	const painPoints = [
		{
			title: 'You are the one everyone comes back to.',
			body: 'When something breaks, you step in yourself, even after you built a team so you would not have to.'
		},
		{
			title: 'Family is on the team.',
			body: 'Every business decision is also a family decision, and the line between the two is all over the place.'
		},
		{
			title: 'Your managers wait to be rescued.',
			body: 'They bring you the problem instead of a plan, and you take it, because it is faster.'
		},
		{
			title: 'You override your intuition.',
			body: 'You knew, and you went with the room anyway. Then you carry the anger at yourself.'
		},
		{
			title: 'There is no space that is only yours.',
			body: 'No time alone, feelings that have had nowhere to go for years, and rest that is always next month.'
		},
		{
			title: 'You keep your word to everyone except yourself.',
			body: 'You hold the standard for everyone around you, and quietly let yourself off the hook.'
		}
	];

	const movements = [
		{
			word: 'Acknowledge',
			attention: 'Attention on you',
			color: 'text-water',
			question: 'Where am I now? How am I showing up?',
			body: 'We start with what is actually happening in you: what you feel, what you believe, how you react, what you are avoiding.'
		},
		{
			word: 'Reflect',
			attention: 'Attention on your relationships and systems',
			color: 'text-spirit',
			question: 'What is shaping what happens between us?',
			body: 'The picture gets bigger: the people, roles, histories, power and family patterns around you, and what the system rewards.'
		},
		{
			word: 'Intend',
			attention: 'Attention on your values and vision',
			color: 'text-air',
			question: 'What do I want to stand for here?',
			body: 'We come back to what matters to you, what is yours to carry and what is not, and what coherence would look like in this situation.'
		},
		{
			word: 'Practise',
			attention: 'Attention on action',
			color: 'text-fire',
			question: 'What is one thing I will do differently?',
			body: 'One new behaviour, small enough to try before we meet again. Then we look together at what it taught you.'
		}
	];

	// Add new testimonials here: name, role, quote, and an optional photo in /static/testimonials/.
	const testimonials = [
		{
			name: 'Hayfa Sdiri',
			role: 'Chief Impact Officer, Rivet',
			photo: '/testimonials/hayfa-sdiri.webp',
			quote:
				"Fatma has the gift of curating spaces that feel like home. She guides you back to yourself, with glimpses of who you're meant to be. I've had the ultimate pleasure of witnessing her work this magic in one-on-one and group settings, virtually and in real life."
		},
		{
			name: 'Soumeya Rachedi',
			role: 'CEO, NXT Evolution',
			photo: '/testimonials/soumeya.jpeg',
			quote:
				"Working with Fatma is honestly incredible. She brings so much to the table: depth of knowledge, sharp insight, creative thinking, and a kind of intuitive leadership that's rare to find. Her facilitation skills are out of this world."
		},
		{
			name: 'Meredith Haberfeld',
			role: 'Founder CEO, Think Human',
			photo: '/testimonials/meredith-haberfeld.webp',
			quote:
				'Fatma has given so much to ThinkHuman over these past 7 years, with integrity, wisdom, and a heart that sees the sacred in every moment. She builds deep relationships and brings fierce creativity and devotion to everything she touches.'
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
		content="Coaching for women shaped by cultures of collective care, building and leading in an individualistic world. Relational, systemic and embodied, with Fatma Ghedira."
	/>
</svelte:head>

<!-- Hero -->
<section class="relative py-32 bg-gradient-to-b from-earth-primary/10 to-background">
	<div class="container mx-auto px-4 md:px-6">
		<div class="grid grid-cols-1 lg:grid-cols-5 gap-12 items-center">
			<div class="lg:col-span-3">
				<p class="text-sm text-water font-semibold mb-4 uppercase tracking-wider">Coaching for women</p>
				<h1 class="text-4xl md:text-5xl font-bold mb-8 text-foreground leading-tight">
					For women shaped by cultures of collective care, building and leading in an individualistic world.
				</h1>
				<p class="text-lg text-foreground mb-4 leading-relaxed">
					I am one of them. We grew up knowing who in the family is not doing well, who needs a call, whose house needs
					hands this week. We carry all of that into the companies we build and the teams we lead, and we lead inside a
					global system that was built on a very different logic.
				</p>
				<p class="text-lg text-muted-foreground mb-8 leading-relaxed">
					My coaching is a space to look at all of it together: you, the relationships you hold, and the systems around
					you.
				</p>
				<div class="flex flex-wrap gap-4">
					<Button variant="default" size="lg" asChild>
						<a href={bookingUrl} target="_blank" rel="noopener">Book a discovery call</a>
					</Button>
					<Button variant="outline" size="lg" asChild>
						<a href="#how">How we work</a>
					</Button>
				</div>
			</div>
			<div class="lg:col-span-2">
				<img
					src="/about-story.jpg"
					alt="Fatma standing in the desert at dusk"
					class="rounded-lg shadow-2xl w-full max-w-md mx-auto object-cover"
				/>
			</div>
		</div>
	</div>
</section>

<!-- What I see -->
<section class="py-32 bg-card">
	<div class="container mx-auto px-4 md:px-6">
		<div class="max-w-3xl mx-auto text-center mb-16">
			<h2 class="text-3xl md:text-4xl font-bold mb-6 text-foreground">What I see in my work</h2>
			<p class="text-lg text-muted-foreground leading-relaxed">
				With women founders and CEOs, and especially women leading family businesses, the same things keep coming up.
				If you recognise yourself in some of them, you are in the right place.
			</p>
		</div>
		<div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8">
			{#each painPoints as point, i}
				<AnimateOnScroll delay={(i % 3) * 0.15}>
					<Card class="p-8 h-full border-l-4 border-l-fire">
						<CardContent class="p-0">
							<h3 class="text-xl font-bold mb-3 text-foreground">{point.title}</h3>
							<p class="text-muted-foreground leading-relaxed">{point.body}</p>
						</CardContent>
					</Card>
				</AnimateOnScroll>
			{/each}
		</div>
	</div>
</section>

<!-- Both sides -->
<section class="py-32 bg-background">
	<div class="container mx-auto px-4 md:px-6">
		<div class="max-w-3xl mx-auto">
			<h2 class="text-3xl md:text-4xl font-bold mb-8 text-foreground">This is not about which culture is better</h2>
			<p class="text-lg text-muted-foreground mb-6 leading-relaxed">
				The cultures many of us come from hold deep solidarity. People show up for each other, we belong somewhere, and
				we feel responsible for more than ourselves. They also come with a lack of boundaries, obligations that are hard
				to refuse, and a lot of emotional retaliation when you step out of the role you were given. And the
				individualistic world has its own costs: isolation, transactional relationships, and care that nobody sees.
			</p>
			<p class="text-lg text-muted-foreground mb-10 leading-relaxed">
				So we look at both worlds honestly. You keep what is life-giving, you question what is harmful, and you find
				your own way of relating and leading.
			</p>
			<blockquote class="border-l-4 border-earth-primary pl-6 py-2 mb-10">
				<p class="text-2xl md:text-3xl font-heading text-foreground leading-snug">
					Not abandoning your relationships to succeed, and not abandoning yourself to sustain them.
				</p>
			</blockquote>
			<p class="text-lg text-muted-foreground leading-relaxed">
				I also work with women who already hold power in Western institutions and want to lead differently, so they
				don't become the ones who carry patriarchy forward.
			</p>
		</div>
	</div>
</section>

<!-- Business -->
<section class="py-32 bg-sage/40">
	<div class="container mx-auto px-4 md:px-6">
		<div class="grid grid-cols-1 lg:grid-cols-2 gap-16 items-start">
			<div>
				<h2 class="text-3xl md:text-4xl font-bold mb-8 text-foreground">
					How you hold your relationships becomes how your business runs
				</h2>
				<p class="text-lg text-muted-foreground mb-6 leading-relaxed">
					A business is a web of relationships before it is anything else. Who gets rescued, who decides, who absorbs
					the crisis, who is allowed to say no: all of that slowly gets built into the way the company works. It becomes
					the systems and the processes.
				</p>
				<p class="text-lg text-muted-foreground mb-8 leading-relaxed">
					That is why the coaching does not stop at you. When the way you hold your relationships changes, the structure
					around you can change with it.
				</p>
				<div class="space-y-4">
					<p class="text-xl font-heading text-foreground">"When there is no process, the boundaries are all over the place."</p>
					<p class="text-xl font-heading text-foreground">"This is not a people problem. It is a systems problem."</p>
					<p class="text-xl font-heading text-foreground">"You are not just running a business, you are building people."</p>
				</div>
			</div>
			<Card class="p-8 md:p-10 bg-background">
				<CardContent class="p-0">
					<p class="text-sm text-water font-semibold mb-2 uppercase tracking-wider">What changed for one client</p>
					<h3 class="text-2xl font-bold mb-6 text-foreground">A woman leading her family's business, over a year of coaching</h3>
					<ul class="space-y-4 text-muted-foreground leading-relaxed">
						<li class="flex gap-3">
							<span class="text-earth-primary font-bold">•</span>
							<span>She set clear boundaries with family members on the team, and said no to the "urgent" meeting that was not urgent.</span>
						</li>
						<li class="flex gap-3">
							<span class="text-earth-primary font-bold">•</span>
							<span>She stopped stepping in herself every time a team failed to organise, and handed it back to her managers.</span>
						</li>
						<li class="flex gap-3">
							<span class="text-earth-primary font-bold">•</span>
							<span>She built a leadership group she can actually rely on.</span>
						</li>
						<li class="flex gap-3">
							<span class="text-earth-primary font-bold">•</span>
							<span>She chose a new role for herself, and opened the next chapter of the business.</span>
						</li>
					</ul>
				</CardContent>
			</Card>
		</div>
	</div>
</section>

<!-- Philosophy -->
<section class="py-32 bg-background">
	<div class="container mx-auto px-4 md:px-6">
		<div class="max-w-3xl mx-auto">
			<h2 class="text-3xl md:text-4xl font-bold mb-8 text-foreground">Relationships are the smallest unit</h2>
			<p class="text-lg text-muted-foreground mb-6 leading-relaxed">
				I believe we are the sum of our relations. The way we connect is made of small moments, how we greet each other,
				how we stand for the conversations that need to be had. If that smallest unit doesn't feel right, how can you
				expect any other parts that demand more depth to stick?
			</p>
			<p class="text-lg text-muted-foreground mb-6 leading-relaxed">
				We all move between systems every day: our body and our self, our family, our work and our communities, and the
				society and wider world we are part of. Our ancestors run through all of them. And we don't always carry the same
				self from one to the other. Some of us are more patient with strangers than with the people we love. Some of us
				listen beautifully at work and not at home.
			</p>
			<p class="text-lg text-foreground leading-relaxed">
				This is what I call <strong>relational integrity</strong>: a compass you carry as you cross from one system to
				another. It doesn't mean being the same self everywhere, and it doesn't mean being in perfect harmony with
				everyone. Quite the opposite. It means keeping your kindness, your clarity and your values with you as you cross
				the boundaries between the worlds you belong to.
			</p>
		</div>
	</div>
</section>

<!-- How we work -->
<section id="how" class="py-32 bg-card scroll-mt-16">
	<div class="container mx-auto px-4 md:px-6">
		<div class="max-w-3xl mx-auto text-center mb-16">
			<h2 class="text-3xl md:text-4xl font-bold mb-6 text-foreground">How we work together</h2>
			<p class="text-lg text-muted-foreground leading-relaxed">
				Four movements, each with its own focus. They are not steps we march through. They are places we keep coming
				back to, in the order your life asks for.
			</p>
		</div>
		<div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-8 mb-16">
			{#each movements as m, i}
				<AnimateOnScroll delay={i * 0.15}>
					<Card class="p-8 h-full">
						<CardContent class="p-0">
							<p class="text-5xl font-heading font-bold mb-4 {m.color}">{m.word[0]}</p>
							<h3 class="text-2xl font-bold mb-1 text-foreground">{m.word}</h3>
							<p class="text-sm font-semibold uppercase tracking-wider mb-4 {m.color}">{m.attention}</p>
							<p class="italic text-foreground mb-4">{m.question}</p>
							<p class="text-muted-foreground leading-relaxed">{m.body}</p>
						</CardContent>
					</Card>
				</AnimateOnScroll>
			{/each}
		</div>
		<div class="grid grid-cols-1 md:grid-cols-3 gap-8 max-w-5xl mx-auto">
			<div>
				<h3 class="text-lg font-bold mb-2 text-foreground">We start with the body</h3>
				<p class="text-muted-foreground leading-relaxed">
					Every session opens with how you feel in your body today. It usually knows before we do.
				</p>
			</div>
			<div>
				<h3 class="text-lg font-bold mb-2 text-foreground">The thinking stays yours</h3>
				<p class="text-muted-foreground leading-relaxed">
					I offer ideas and, when it helps, advice. But you do the first pass. You write it, I coach it.
				</p>
			</div>
			<div>
				<h3 class="text-lg font-bold mb-2 text-foreground">A written reflection after every session</h3>
				<p class="text-muted-foreground leading-relaxed">
					What emerged, what we uncovered, and what you are practising next, so the work does not fade by Tuesday.
				</p>
			</div>
		</div>
	</div>
</section>

<!-- Format -->
<section class="py-32 bg-background">
	<div class="container mx-auto px-4 md:px-6">
		<h2 class="text-3xl md:text-4xl font-bold text-center mb-16 text-foreground">The shape of our work</h2>
		<div class="grid grid-cols-1 lg:grid-cols-2 gap-8 max-w-5xl mx-auto">
			<Card class="p-8 md:p-10 border-2 border-earth-primary">
				<CardContent class="p-0">
					<p class="text-sm text-water font-semibold mb-2 uppercase tracking-wider">Recommended</p>
					<h3 class="text-2xl font-bold mb-4 text-foreground">Six-month partnership</h3>
					<p class="text-muted-foreground mb-6 leading-relaxed">
						Patterns, relationships and structures take time to surface and to change. Six months gives them that time.
					</p>
					<ul class="space-y-2 text-muted-foreground">
						<li>• Sessions every week or every other week</li>
						<li>• In person in Bali, or online wherever you are</li>
						<li>• A written reflection after every session</li>
						<li>• One practice to carry between sessions</li>
					</ul>
				</CardContent>
			</Card>
			<Card class="p-8 md:p-10">
				<CardContent class="p-0">
					<p class="text-sm text-water font-semibold mb-2 uppercase tracking-wider">Focused</p>
					<h3 class="text-2xl font-bold mb-4 text-foreground">Three-month partnership</h3>
					<p class="text-muted-foreground mb-6 leading-relaxed">
						For one defined challenge or transition, when you want to start somewhere concrete.
					</p>
					<ul class="space-y-2 text-muted-foreground">
						<li>• Sessions every week or every other week</li>
						<li>• In person in Bali, or online</li>
						<li>• A written reflection after every session</li>
						<li>• A review together at the end</li>
					</ul>
				</CardContent>
			</Card>
		</div>
		<p class="text-center text-muted-foreground mt-12">
			We begin with a free discovery call, to see if we are the right fit.
		</p>
	</div>
</section>

<!-- Testimonials -->
<section class="py-32 bg-card">
	<div class="container mx-auto px-4 md:px-6">
		<h2 class="text-3xl md:text-4xl font-bold text-center mb-12 text-foreground">In their words</h2>
		<div class="grid grid-cols-1 md:grid-cols-3 gap-8">
			{#each testimonials as t}
				<Card class="p-6">
					<div class="flex items-center gap-4 mb-4">
						{#if t.photo}
							<img src={t.photo} alt={t.name} class="w-16 h-16 rounded-full object-cover" />
						{/if}
						<div>
							<p class="font-semibold text-foreground">{t.name}</p>
							<p class="text-sm text-muted-foreground">{t.role}</p>
						</div>
					</div>
					<CardContent class="p-0">
						<p class="text-muted-foreground italic">"{t.quote}"</p>
					</CardContent>
				</Card>
			{/each}
		</div>
		<p class="text-center text-muted-foreground mt-16 max-w-3xl mx-auto leading-relaxed">
			Organisational psychologist and executive coach. Two master's degrees in psychology from Columbia University, and
			more than fifteen years of practice with leaders and teams at organisations including Google, Snapchat and PwC.
		</p>
	</div>
</section>

<!-- Systems of care -->
<section class="py-32 bg-gradient-to-b from-spirit/10 to-background">
	<div class="container mx-auto px-4 md:px-6">
		<div class="max-w-3xl mx-auto">
			<p class="text-sm text-spirit font-semibold mb-4 uppercase tracking-wider">What I'm exploring</p>
			<h2 class="text-3xl md:text-4xl font-bold mb-8 text-foreground">Systems of care</h2>
			<p class="text-lg text-muted-foreground mb-6 leading-relaxed">
				A few hours after I gave birth, two words came to me: systems of care. I gave birth in a natural birthing center,
				and I saw what a system of care can do for a family at such a special time. The quality of care was there even
				when their leader was not. Something was done right.
			</p>
			<p class="text-lg text-muted-foreground mb-6 leading-relaxed">
				I realised it is what I have been wanting to work on my whole life. That is what I want the next generation of
				businesses, communities and movements to be like. So I am researching how care emerges, in families, in
				companies, in land-based communities and in public institutions. It looks different in every system, and it
				always starts from the smallest unit: a relationship.
			</p>
			<p class="text-lg text-foreground leading-relaxed">
				I write about it in <em>Seeing Together</em>, my journal on Substack.
			</p>
		</div>
	</div>
</section>

<!-- Essays -->
<section class="py-32 bg-background">
	<div class="container mx-auto px-4 md:px-6">
		<h2 class="text-3xl md:text-4xl font-bold text-center mb-4 text-foreground">Read my thinking</h2>
		<p class="text-lg text-muted-foreground text-center mb-12 max-w-2xl mx-auto">
			A few essays from Seeing Together that sit underneath this work.
		</p>
		<div class="grid grid-cols-1 md:grid-cols-2 gap-6 max-w-5xl mx-auto">
			{#each essays as e}
				<a href={e.url} target="_blank" rel="noopener" class="group block">
					<Card class="p-6 h-full transition-shadow group-hover:shadow-lg">
						<CardContent class="p-0">
							<h3 class="text-xl font-bold mb-2 text-foreground group-hover:text-earth-primary transition-colors">
								{e.title}
							</h3>
							<p class="text-muted-foreground mb-4">{e.line}</p>
							<p class="text-sm font-semibold text-earth-primary">Read on Substack →</p>
						</CardContent>
					</Card>
				</a>
			{/each}
		</div>
		<div class="text-center mt-10">
			<a
				href="https://fatmaghedira.substack.com"
				target="_blank"
				rel="noopener"
				class="text-earth-primary font-semibold hover:underline">All essays in Seeing Together</a
			>
		</div>
	</div>
</section>

<!-- Closing CTA -->
<section class="py-32 bg-footer-dark text-white">
	<div class="container mx-auto px-4 md:px-6 text-center max-w-3xl">
		<h2 class="text-3xl md:text-4xl font-bold mb-6 text-white">If you recognised yourself here, let's talk.</h2>
		<p class="text-lg text-white/80 mb-10 leading-relaxed">
			A thirty-minute call, no preparation needed. We will see what you are carrying and whether this is the right space
			for it.
		</p>
		<Button variant="secondary" size="lg" asChild>
			<a href={bookingUrl} target="_blank" rel="noopener">Book a discovery call</a>
		</Button>
	</div>
</section>
