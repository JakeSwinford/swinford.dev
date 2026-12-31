<script lang="ts">
	const contact = 'jake@swinford.dev';
	const about = 'Answers about your Glowed plan, your things and your days, and how to write to us.';
</script>

<svelte:head>
	<title>Glowed support</title>
	<meta name="description" content={about} />
	<meta name="robots" content="noindex" />
	<meta property="og:title" content="Glowed support" />
	<meta property="og:description" content={about} />
	<meta property="og:type" content="website" />
</svelte:head>

<main class="page">
	<header>
		<img src="/glowed/icon.png" alt="" width="72" height="72" />
		<h1>Glowed support</h1>
	</header>

	<section class="write" aria-labelledby="write">
		<h2 id="write">Write to us</h2>
		<p><a href="mailto:{contact}?subject=Glowed">{contact}</a></p>
		<p>Tell us what happened and which iPhone you have. A screenshot helps.</p>
	</section>

	<section>
		<h2>Your plan</h2>
		<details>
			<summary>How do I cancel?</summary>
			<p>
				In Glowed, open Routines, tap the gear, then Change or cancel. Or do it in your iPhone’s
				settings: tap your name, then Subscriptions.
			</p>
			<p>
				Cancel at least 24 hours before your free days end or your plan renews. You can keep using
				Glowed until the days you have are over.
			</p>
			<p>Deleting the app doesn’t cancel your plan.</p>
		</details>
		<details>
			<summary>I paid, but Glowed asks me to pay again</summary>
			<p>
				Tap Restore, below the price. Your iPhone has to be signed in to the App Store with the
				Apple Account you paid with.
			</p>
		</details>
		<details>
			<summary>Can I get my money back?</summary>
			<p>
				You pay Apple, so Apple decides about refunds. You can ask for one at
				<a href="https://reportaproblem.apple.com">reportaproblem.apple.com</a>.
			</p>
		</details>
		<details>
			<summary>What happens to my things when my plan ends?</summary>
			<p>They stay. Start a plan again and everything is still there.</p>
		</details>
	</section>

	<section>
		<h2>Your things</h2>
		<details>
			<summary>How do I move to a new iPhone?</summary>
			<p>
				On your old iPhone, open Routines, tap the gear, then Log in. Wait until it says “Saved in
				your iCloud”.
			</p>
			<p>
				On your new iPhone, tap Log in on the very first page, and everything comes back. Use the
				same Apple Account on both.
			</p>
		</details>
		<details>
			<summary>I never logged in. Can you bring my things back?</summary>
			<p>
				We can’t, because we never have a copy. If you back up your iPhone, Glowed is in that
				backup and comes back with it.
			</p>
		</details>
		<details>
			<summary>How do I delete everything?</summary>
			<p>
				Open Routines, tap the gear, then Delete everything. It goes from your iPhone and, if you’re
				logged in, from your iCloud, for good. It doesn’t cancel your plan.
			</p>
			<p>If your plan is over, you’ll find it on the page with the price.</p>
		</details>
	</section>

	<section>
		<h2>Your days</h2>
		<details>
			<summary>I can’t do something today</summary>
			<p>
				On Today, swipe it to the left, then move it to another day or skip it. Do the rest and your
				day still glows.
			</p>
		</details>
		<details>
			<summary>I forgot to check something off</summary>
			<p>
				Until 4 in the morning it still counts for the day before. After that, tap “Forgot something
				yesterday?” on Today.
			</p>
		</details>
		<details>
			<summary>How do I add or change a habit?</summary>
			<p>To add one, tap the plus. To change one or take it out, open Routines, tap it, then Change.</p>
		</details>
		<details>
			<summary>My steps don’t count</summary>
			<p>
				Open Routines, tap the gear and turn on Count my steps. You’ll see it once a step goal, like
				10K steps, is in your routine.
			</p>
			<p>
				Still nothing? Open the Health app, tap your picture, then Apps, then Glowed, and turn on
				Steps.
			</p>
		</details>
		<details>
			<summary>I don’t get reminders</summary>
			<p>
				Open Routines, tap the gear and look under Reminders. If it says Turn them on, tap it. You
				get two a day at most, and none when there’s nothing left to do.
			</p>
		</details>
		<details>
			<summary>How do I add the widget?</summary>
			<p>
				Touch and hold your Home Screen until the apps wiggle. Tap Edit, then Add Widget, and search
				for Glowed.
			</p>
		</details>
	</section>

	<footer>
		<p>Glowed is for iPhones with iOS 18 or later. <a href="/glowed/privacy">Privacy policy</a></p>
	</footer>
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

	section {
		margin-top: 36px;
	}

	h2 {
		font-size: 20px;
		font-weight: 600;
		line-height: 1.3;
		letter-spacing: -0.012em;
	}

	p {
		text-wrap: pretty;
	}

	.write {
		margin-top: 28px;
		padding: 20px 22px 22px;
		border-radius: 22px;
		background: #fdf0f7;
	}

	.write p {
		margin-top: 6px;
	}

	.write a {
		font-weight: 600;
	}

	details {
		border-bottom: 1px solid #ebe8f0;
	}

	h2 + details {
		margin-top: 6px;
	}

	summary {
		display: flex;
		align-items: center;
		justify-content: space-between;
		gap: 16px;
		padding: 14px 0;
		font-weight: 500;
		line-height: 1.35;
		cursor: pointer;
		list-style: none;
		-webkit-tap-highlight-color: transparent;
	}

	summary::-webkit-details-marker {
		display: none;
	}

	summary::after {
		content: '';
		flex: none;
		width: 9px;
		height: 9px;
		margin-right: 4px;
		border: solid #de1286;
		border-width: 0 2px 2px 0;
		transform: translateY(-2px) rotate(45deg);
	}

	details[open] summary::after {
		transform: translateY(2px) rotate(225deg);
	}

	details p {
		padding-right: 28px;
		color: #4b465c;
	}

	details p + p {
		margin-top: 10px;
	}

	details p:last-child {
		padding-bottom: 18px;
	}

	a {
		color: #b80d6e;
	}

	footer {
		margin-top: 40px;
		font-size: 15px;
		color: #6a6679;
	}

	@media (prefers-reduced-motion: no-preference) {
		summary::after {
			transition: transform 180ms cubic-bezier(0.23, 1, 0.32, 1);
		}
	}
</style>
