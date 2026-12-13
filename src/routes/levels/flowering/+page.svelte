<script>
    import img from '#lib/assets/img/level3.jpg';
</script>

<svelte:head>
    <title>latesky</title>
</svelte:head>

<h1>level 3</h1>
<img src={img} alt="a picture of fireworks!?">
<p>fireworks from a top view!</p>

<span title="BE CAREFUL HERE! YOU MAY SEE THE HINT WHEN YOU DON'T WANT TO!"></span>
<span title="TO SOLVE THE PUZZLE, CLUE WILL NOT BE IN THE HELP SECTION. EVER!"></span>
<span title="IF YOU STILL DECIDE TO LOOK OVER THERE AND SPOIL THE GAME FOR YOURSELF BY GETTING A HINT WHEN YOU DIDN'T WANT TO, IT WON'T BE MY FAULT!"></span>

<div class="help">
    <ul>
        <li><span title="notice the name of the tab between different levels">hover for hint</span></li>
        <li>after you find the answer to the puzzle, amend it to the url in the following way: <br>
            <code>..vercel.app/<span>levels/[answer]</span></code>
        </li>
    </ul>
</div>
