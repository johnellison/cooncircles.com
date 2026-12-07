<script lang="ts">
	import { Button } from '$lib/components/ui/button';
	import { Card, CardContent } from '$lib/components/ui/card';
	import AnimateOnScroll from '$lib/components/AnimateOnScroll.svelte';

	const bookingUrl = 'https://calendly.com/fatma-ghedira/30min';

	const painPoints = [
		{
			title: '"Everyone relies on me, and I don\'t know where I end."',
			body: 'Being the one everyone counts on has become part of who you are. Responsibility has quietly turned into over-responsibility.'
		},
		{
			title: '"Everything comes back to me."',
			body: 'You built a team, and still every decision and every crisis lands on your desk. Nobody else seems to take ownership.'
		},
		{
			title: '"I\'m a different person with my family than at work."',
			body: 'You are patient and clear in one place, and short or silent in another. What you learned in one world doesn\'t travel to the other.'
		},
		{
			title: '"I can\'t set a boundary without feeling guilty."',
			body: 'Saying no feels like abandoning someone, so you say yes, and then you carry the resentment.'
		},
		{
			title: '"I know what I believe, but I struggle to act on it."',
			body: 'There is a gap between your values and the way you actually lead, decide and relate, and you can feel it.'
		},
		{
			title: '"How do I grow without abandoning my people?"',
			body: 'Your ambition pulls you forward, the expectations you grew up with pull you back, and you keep repeating patterns you inherited.'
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

	const process = [
		{
			title: 'A chemistry call',
			detail: 'Free · 30 to 45 minutes',
			body: 'We feel into the chemistry between us, and start talking about what you want from coaching: your intentions, and what you are carrying right now.'
		},
		{
			title: 'We choose the rhythm',
			detail: 'Weekly or every two weeks',
			body: 'If it feels right for both of us, we agree on your coaching intentions and the cadence that fits your life and what you are working on.'
		},
		{
			title: 'Six months together',
			detail: 'My preferred length',
			body: 'Six months gives the work time to go deep and to show up in your life, your relationships and your business, not just in our sessions.'
		}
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
			role: 'ThinkHuman',
			quote:
				'Your presence has been a guiding light, rooted in justice, belonging, and quiet strength. Thank you for creating space, opening doors, and walking boldly in your divine power. Your impact is lasting.'
		},
		{
			name: 'Pam',
			role: 'Peer facilitator',
			quote: 'Thank you for always being so genuine and creating space for connection and intentionality in everything you do.'
		},
		{
			name: 'Lauren',
			role: 'Collaborator',
			quote:
				'You are a light in this world that brightens the moment for everyone who has the fortune to experience it. Keep living in your truth and bringing all that you are to everything you pursue.'
		},
		{
			name: 'Mariya',
			role: 'Co-creator',
			quote:
				"You've grown so much professionally, as a friend, as a sister, and most importantly as a human. Thank you for allowing me to be a part of your journey."
		},
		{
			name: 'LaToya',
			role: 'Collaborator',
			quote:
				"I never forgot the first day I met you. So bright, so brilliant, and such an amazing human. There are not too many people I've met who feel like family."
		},
		{
			name: 'Shawntay',
			role: 'Co-creator',
			quote: 'You bring such a beautiful energy: spiritual, creative, and so genuine. Thank you for making all of our lives better.'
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
		content="Coaching for women who build and lead: founders, executives and community builders. Relational, systemic and embodied, with Fatma Ghedira."
	/>
</svelte:head>

<!-- Hero -->
<section class="relative py-32 bg-gradient-to-b from-earth-primary/10 to-background">
	<div class="container mx-auto px-4 md:px-6">
		<div class="grid grid-cols-1 lg:grid-cols-5 gap-12 items-center">
			<div class="lg:col-span-3">
				<p class="text-sm text-water font-semibold mb-4 uppercase tracking-wider">Coaching for women who build and lead</p>
				<h1 class="text-4xl md:text-5xl font-bold mb-8 text-foreground leading-tight">Leadership is never just individual.</h1>
				<p class="text-lg text-foreground mb-4 leading-relaxed">
					You lead a company, a team, a community or a family, and you carry far more than your job description: the
					people who rely on you, the ones who are not doing well, the expectations you grew up with, and the ones you are
					trying to change.
				</p>
				<p class="text-lg text-muted-foreground mb-8 leading-relaxed">
					My coaching is a space to look at all of it together: you, the relationships you hold, and the systems around
					you. So you can lead, build and use your power on your own terms.
				</p>
				<div class="flex flex-wrap gap-4">
					<Button variant="default" size="lg" asChild>
						<a href={bookingUrl} target="_blank" rel="noopener">Book a chemistry call</a>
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
			<h2 class="text-3xl md:text-4xl font-bold mb-6 text-foreground">What women bring to me</h2>
			<p class="text-lg text-muted-foreground leading-relaxed">
				Nobody arrives saying "I want to work on my relational integrity." They arrive with something like this. If you
				recognise yourself in some of them, you are in the right place.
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
			<h2 class="text-3xl md:text-4xl font-bold mb-8 text-foreground">Who I work with</h2>
			<p class="text-lg text-muted-foreground mb-6 leading-relaxed">
				Women who are building, leading or shaping the worlds around them: founders, executives, women leading family
				businesses, community builders. Women whose decisions reach far beyond their own lives.
			</p>
			<p class="text-lg text-muted-foreground mb-6 leading-relaxed">
				Many of them, like me, come from African, Asian, Latin American and Middle Eastern cultures, or grew up between
				them. We grew up knowing who in the family is not doing well, who needs a call, whose house needs hands this
				week. We act as systems of care for our families, our friends and our communities, and we carry that into the
				companies we build and the teams we lead, inside a global system built on a very different logic. That is a lot
				of invisible work, and it is rarely named.
			</p>
			<p class="text-lg text-muted-foreground mb-6 leading-relaxed">
				This is not about which culture is better. The cultures many of us come from hold deep solidarity. People show up for each other, we belong somewhere, and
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

<!-- Process -->
<section class="py-32 bg-background">
	<div class="container mx-auto px-4 md:px-6">
		<h2 class="text-3xl md:text-4xl font-bold text-center mb-4 text-foreground">How we begin</h2>
		<p class="text-lg text-muted-foreground text-center mb-16 max-w-2xl mx-auto">
			Patterns, relationships and structures take time to surface and to change. This is the rhythm I have found works.
		</p>
		<div class="grid grid-cols-1 md:grid-cols-3 gap-8 max-w-6xl mx-auto">
			{#each process as step, i}
				<AnimateOnScroll delay={i * 0.15}>
					<Card class="p-8 h-full {i === 2 ? 'border-2 border-earth-primary' : ''}">
						<CardContent class="p-0">
							<p class="text-5xl font-heading font-bold text-earth-primary/40 mb-4">{i + 1}</p>
							<h3 class="text-2xl font-bold mb-2 text-foreground">{step.title}</h3>
							<p class="text-sm text-water font-semibold uppercase tracking-wider mb-4">{step.detail}</p>
							<p class="text-muted-foreground leading-relaxed">{step.body}</p>
						</CardContent>
					</Card>
				</AnimateOnScroll>
			{/each}
		</div>
		<p class="text-center text-muted-foreground mt-12 max-w-2xl mx-auto">
			Sessions in person in Bali, or online wherever you are. A written reflection after every session.
		</p>
		<div class="flex justify-center mt-10">
			<Button variant="default" size="lg" asChild>
				<a href={bookingUrl} target="_blank" rel="noopener">Book a chemistry call</a>
			</Button>
		</div>
	</div>
</section>

<!-- Testimonials -->
<section class="py-32 bg-card">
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
		<div class="columns-1 md:columns-2 lg:columns-4 gap-6">
			{#each voices as v}
				<div class="break-inside-avoid mb-6 rounded-lg bg-background p-6 border border-border">
					<p class="text-muted-foreground italic mb-4 leading-relaxed">"{v.quote}"</p>
					<p class="text-sm font-semibold text-foreground">{v.name}</p>
					<p class="text-xs text-muted-foreground">{v.role}</p>
				</div>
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
			A free chemistry call of 30 to 45 minutes, no preparation needed. We will see what you are carrying and whether
			this is the right space for it.
		</p>
		<Button variant="secondary" size="lg" asChild>
			<a href={bookingUrl} target="_blank" rel="noopener">Book a chemistry call</a>
		</Button>
	</div>
</section>
