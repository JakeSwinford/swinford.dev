<script lang="ts">
	const updated = 'December 30, 2026';
	const contact = 'jake@swinford.dev';
	const about =
		'What you put into Glowed stays on your iPhone and, if you log in, in your own iCloud. We can’t see any of it.';
</script>

<svelte:head>
	<title>Glowed privacy policy</title>
	<meta name="description" content={about} />
	<meta name="robots" content="noindex" />
	<meta property="og:title" content="Glowed privacy policy" />
	<meta property="og:description" content={about} />
	<meta property="og:type" content="website" />
</svelte:head>

<main class="page">
	<header>
		<img src="/glowed/icon.png" alt="" width="72" height="72" />
		<h1>Glowed privacy policy</h1>
		<p class="date">Last updated {updated}</p>
	</header>

	<section class="short" aria-labelledby="short">
		<h2 id="short">The short version</h2>
		<ul>
			<li>What you put into Glowed stays on your iPhone.</li>
			<li>If you log in with Apple, it’s also saved in your own iCloud.</li>
			<li>We can’t see any of it. Glowed has no server, no ads and no tracking.</li>
			<li>You can delete all of it in the app, anytime.</li>
		</ul>
	</section>

	<section>
		<h2>What you put in</h2>
		<p>
			Glowed saves your name, your answers from setup, your promise and signature, your routine and
			what you’ve done, your bookings, the days you’re away, how you feel, your journal and your
			vision board. It uses them to plan your days and show you how you’re doing, and for nothing
			else.
		</p>
		<p>
			All of it is saved on your iPhone. If you back up your iPhone, Glowed is part of that backup,
			like your other apps.
		</p>
	</section>

	<section>
		<h2>Logging in and iCloud</h2>
		<p>
			You don’t have to log in. If you do, Glowed saves the same things in the private part of your
			own iCloud, so a new iPhone can bring them back. We can’t open it.
		</p>
		<p>
			We ask Apple for your name, to fill in what we call you. We don’t ask for your email address.
			Apple also gives the app a code that stands for your account. It stays on your iPhone.
		</p>
	</section>

	<section>
		<h2>Apple Health</h2>
		<p>
			If you say yes, Glowed reads your steps from Apple Health, so your step goal checks itself
			off. It reads nothing else and never writes anything there.
		</p>
		<p>
			Your step counts are never saved and never leave your iPhone. Only the check mark on your step
			goal is saved, like everything else you’ve done. You can turn this off in Glowed’s settings.
		</p>
	</section>

	<section>
		<h2>Photos, reminders and Face ID</h2>
		<ul>
			<li>Glowed only gets the photos you pick for your journal and your board.</li>
			<li>Reminders are made on your iPhone. They don’t come from a server.</li>
			<li>If you lock your journal, your iPhone checks that it’s you and only tells us yes or no.</li>
			<li>A picture you share goes where you send it, and nowhere else.</li>
		</ul>
	</section>

	<section>
		<h2>Paying</h2>
		<p>
			You pay Apple, not us. We never see your card. Glowed only asks the App Store whether your
			plan is running.
		</p>
	</section>

	<section>
		<h2>What we do get</h2>
		<p>
			Apple shows us how many people download and pay for Glowed. From people who chose to share it
			with app developers, we also get crash reports and numbers about how the app is used. None of
			it says who you are.
		</p>
		<p>
			If you email us, we have your address and what you wrote. We use it to answer you, and delete
			it when you ask.
		</p>
		<p>We don’t sell or share anything about you. The only other company the app uses is Apple:</p>
		<p><a href="https://www.apple.com/legal/privacy/">Apple’s privacy policy</a></p>
	</section>

	<section>
		<h2>Deleting everything</h2>
		<p>
			In Glowed, open Settings and tap Delete everything. It goes from your iPhone and from your
			iCloud, for good. If you’re offline, your iCloud is emptied the next time you open Glowed with
			a connection.
		</p>
		<p>
			Two things to know: if you’ve logged out, log in again first, or what’s in your iCloud stays
			there. The same goes for deleting only the app. That way you can still get it all back.
		</p>
		<p>Deleting doesn’t cancel your plan. You do that in your iPhone’s settings: tap your name, then Subscriptions.</p>
	</section>

	<section>
		<h2>Children</h2>
		<p>Glowed is made for adults. It isn’t meant for children under 13.</p>
	</section>

	<section>
		<h2>If this changes</h2>
		<p>The new version will be on this page, with a new date at the top.</p>
	</section>

	<section>
		<h2>Questions</h2>
		<p>
			Glowed is made by Jake Swinford. Write to
			<a href="mailto:{contact}">{contact}</a>, also if you want to know what we have about you.
			Unless you’ve emailed us before, that’s nothing.
		</p>
	</section>
</main>

<style>
	.page {
		width: min(100%, 640px + 2 * 24px);
		margin-inline: auto;
		padding: clamp(32px, 7vh, 72px) 24px 80px;
		font-size: 17px;
		line-height: 1.55;
		color: #1d1a2b;
		overflow-wrap: break-word;
	}

	img {
		display: block;
		border-radius: 22.5%;
	}

	h1 {
		margin-top: 20px;
		font-size: clamp(28px, 7vw, 36px);
		font-weight: 650;
		line-height: 1.15;
		letter-spacing: -0.025em;
		text-wrap: balance;
	}

	.date {
		margin-top: 6px;
		font-size: 15px;
		color: #6a6679;
	}

	section {
		margin-top: 36px;
	}

	h2 {
		font-size: 20px;
		font-weight: 600;
		line-height: 1.3;
		letter-spacing: -0.012em;
	}

	section p,
	section ul {
		margin-top: 8px;
		text-wrap: pretty;
	}

	section p + p {
		margin-top: 12px;
	}

	li {
		position: relative;
		padding-left: 20px;
	}

	li + li {
		margin-top: 6px;
	}

	li::before {
		content: '';
		position: absolute;
		left: 2px;
		top: 0.62em;
		width: 6px;
		height: 6px;
		border-radius: 50%;
		background: #de1286;
	}

	.short {
		padding: 20px 22px 22px;
		border-radius: 22px;
		background: #fdf0f7;
	}

	a {
		color: #b80d6e;
	}
</style>
