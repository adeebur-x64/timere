<script>
	import img from '#lib/assets/img/level20.png';
</script>

<h1>level 20</h1>
<img src={img} alt="a watchful eye" />
<p>keep staring right below. don't look away.</p>
<div class="stage">
	<span class="blink"></span>
</div>

<span title="BE CAREFUL HERE! YOU MAY SEE THE HINT WHEN YOU DON'T WANT TO!"></span>
<span title="TO SOLVE THE PUZZLE, CLUE WILL NOT BE IN THE HELP SECTION. EVER!"></span>
<span
	title="IF YOU STILL DECIDE TO LOOK OVER THERE AND SPOIL THE GAME FOR YOURSELF BY GETTING A HINT WHEN YOU DIDN'T WANT TO, IT WON'T BE MY FAULT!"
></span>

<div class="help">
	<ul>
		<li>
			<span title="watch closely without blinking—or pause the animation">hover for hint</span>
		</li>
		<li>
			after you find the answer to the puzzle, amend it to the url in the following way: <br />
			<code>..vercel.app/<span>levels/[answer]</span></code>
		</li>
	</ul>
</div>

<style>
	.stage {
		min-height: 2.5rem;
	}

	.blink::after {
		content: 'blinkonce';
		color: aqua;
		font-family: monospace;
		font-size: 1.5em;
		opacity: 0;
		animation: flash 6s linear infinite;
	}

	@keyframes flash {
		0%,
		95%,
		100% {
			opacity: 0;
		}
		97% {
			opacity: 1;
		}
	}
</style>
