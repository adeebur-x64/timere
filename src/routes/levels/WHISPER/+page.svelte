<script>
	import img from '#lib/assets/img/level17.png';
</script>

<h1>level 17</h1>
<img src={img} alt="empty focus brackets" />
<p>the pointer can't reach everything on this page.</p>
<button class="focus-spot" type="button" aria-label="keep tabbing"></button>

<span title="BE CAREFUL HERE! YOU MAY SEE THE HINT WHEN YOU DON'T WANT TO!"></span>
<span title="TO SOLVE THE PUZZLE, CLUE WILL NOT BE IN THE HELP SECTION. EVER!"></span>
<span
	title="IF YOU STILL DECIDE TO LOOK OVER THERE AND SPOIL THE GAME FOR YOURSELF BY GETTING A HINT WHEN YOU DIDN'T WANT TO, IT WON'T BE MY FAULT!"
></span>

<div class="help">
	<ul>
		<li><span title="use Tab on your keyboard">hover for hint</span></li>
		<li>
			after you find the answer to the puzzle, amend it to the url in the following way: <br />
			<code>..vercel.app/<span>levels/[answer]</span></code>
		</li>
	</ul>
</div>

<style>
	.focus-spot {
		display: block;
		margin-top: 0.5rem;
		background: transparent;
		border: none;
		padding: 4px 8px;
		font-size: 1.5em;
		cursor: default;
		outline: none;
	}

	.focus-spot:focus::after,
	.focus-spot:focus-visible::after {
		content: 'hiddenfocus';
		color: rgb(255,0,0);
		font-family: monospace;
	}
</style>
