<script lang="ts">
	import bgVideo from '#lib/assets/assets_phantom_background.webm';

	const YOUTUBE_MUSIC_URL = 'https://music.youtube.com/watch?v=0lI_KzhfIBk';

	interface YTPlayer {
		playVideo(): void;
		pauseVideo(): void;
		setVolume(volume: number): void;
		mute(): void;
		unMute(): void;
		destroy(): void;
	}

	interface YTNamespace {
		Player: new (
			el: HTMLElement,
			opts: {
				videoId: string;
				height?: string;
				width?: string;
				playerVars?: Record<string, number | string>;
				events?: {
					onReady?: () => void;
					onStateChange?: (event: { data: number }) => void;
					onError?: (event: { data: number }) => void;
				};
			}
		) => YTPlayer;
	}

	function extractYouTubeId(rawUrl: string): string | null {
		const trimmed = rawUrl.trim();
		if (!trimmed) return null;
		if (/^[a-zA-Z0-9_-]{11}$/.test(trimmed)) return trimmed;
		try {
			const parsed = new URL(trimmed);
			const v = parsed.searchParams.get('v');
			if (v) return v;
			const parts = parsed.pathname.split('/').filter(Boolean);
			if (parsed.hostname.includes('youtu.be') && parts[0]) return parts[0];
			const embedIdx = parts.indexOf('embed');
			if (embedIdx !== -1 && parts[embedIdx + 1]) return parts[embedIdx + 1];
		} catch {
			return null;
		}
		return null;
	}

	const videoId = extractYouTubeId(YOUTUBE_MUSIC_URL);

	let playerHost: HTMLDivElement | undefined = $state();
	let player: YTPlayer | null = $state(null);
	let ready = $state(false);
	let isPlaying = $state(false);
	let volume = $state(77);
	let muted = $state(false);
	let errorMsg = $state('');

	$effect(() => {
		if (!videoId || !playerHost) return;

		let destroyed = false;
		const win = window as Window & {
			YT?: YTNamespace;
			onYouTubeIframeAPIReady?: () => void;
		};

		const initPlayer = () => {
			if (destroyed || !playerHost || !win.YT?.Player) return;
			player = new win.YT.Player(playerHost, {
				videoId,
				height: '1',
				width: '1',
				playerVars: {
					autoplay: 0,
					controls: 0,
					disablekb: 1,
					fs: 0,
					modestbranding: 1,
					rel: 0
				},
				events: {
					onReady: () => {
						if (destroyed || !player) return;
						player.setVolume(volume);
						if (muted) player.mute();
						ready = true;
					},
					onStateChange: (event) => {
						// 1 = PLAYING, 2 = PAUSED, 0 = ENDED
						if (event.data === 1) {
							isPlaying = true;
						} else if (event.data === 2 || event.data === 0) {
							isPlaying = false;
						}
					},
					onError: (event) => {
						isPlaying = false;
						errorMsg =
							event.data === 101 || event.data === 150
								? 'This track has embedding disabled by its owner on YouTube (try a different upload or local audio).'
								: `Could not load track (YouTube error ${event.data}).`;
					}
				}
			});
		};

		if (win.YT?.Player) {
			initPlayer();
		} else {
			const prevReady = win.onYouTubeIframeAPIReady;
			win.onYouTubeIframeAPIReady = () => {
				prevReady?.();
				initPlayer();
			};
			if (!document.querySelector('script[src="https://www.youtube.com/iframe_api"]')) {
				const tag = document.createElement('script');
				tag.src = 'https://www.youtube.com/iframe_api';
				document.head.appendChild(tag);
			}
		}

		return () => {
			destroyed = true;
			player?.destroy();
			player = null;
			ready = false;
			isPlaying = false;
		};
	});

	function togglePlay() {
		if (!player || !ready) return;
		if (isPlaying) {
			player.pauseVideo();
		} else {
			player.playVideo();
		}
	}

	function handleVolumeInput(event: Event) {
		const target = event.currentTarget as HTMLInputElement;
		volume = Number(target.value);
		if (muted && volume > 0) {
			muted = false;
			player?.unMute();
		}
		player?.setVolume(volume);
	}

	function toggleMute() {
		muted = !muted;
		if (!player) return;
		if (muted) {
			player.mute();
		} else {
			player.unMute();
			player.setVolume(volume);
		}
	}
</script>

<video class="bg-video" src={bgVideo} autoplay loop muted playsinline></video>

<div class="yt-hidden" aria-hidden="true">
	<div bind:this={playerHost}></div>
</div>

<div class="content">
	<h1 style="color: rgb(255,0,0);">GAME END</h1>
	<p>congratulations! you figured out all the levels and completed the game!</p>
	<p>here, listen to a GTA VI soundtrack while you rest!</p>
	<p>
		soundtrack in question is: <code
			style="color: rgb(255,0,0); font-weight: bold; text-decoration: underline;"
		>
			Blood In Your Eyes
		</code>
	</p>
	<div class="player-bar" role="region" aria-label="Ending track controls">
		<button
			class="control-btn"
			type="button"
			onclick={togglePlay}
			disabled={!videoId || !ready || Boolean(errorMsg)}
		>
			{#if !videoId}
				no track url
			{:else if !ready && !errorMsg}
				loading...
			{:else if isPlaying}
				pause
			{:else}
				play audio
			{/if}
		</button>

		<button
			class="control-btn mute-btn"
			type="button"
			onclick={toggleMute}
			disabled={!videoId || !ready}
			aria-label={muted ? 'Unmute' : 'Mute'}
		>
			{muted || volume === 0 ? 'muted' : 'vol'}
		</button>

		<input
			class="volume-slider"
			type="range"
			min="0"
			max="100"
			value={muted ? 0 : volume}
			oninput={handleVolumeInput}
			disabled={!videoId || !ready}
			aria-label="Volume"
		/>

		<span class="vol-label">{muted ? 0 : volume}%</span>
	</div>

	{#if !videoId}
		<p class="status-note">
			paste a YouTube Music URL into <code>YOUTUBE_MUSIC_URL</code> in
			<code>phantom/+page.svelte</code>
		</p>
	{:else if errorMsg}
		<p class="status-note error">{errorMsg}</p>
	{/if}

	<span title="YOU ACTUALLY CHECKED INSPECT ELEMENT FOR ONE LAST TIME?"></span>
	<span title="DUDE THE GAME ENDED ACTUALLY! THERE ISN'T A SECRET LEVEL 41 NOW"></span>
	<span title="GO TOUCH SOME GRASS NOW. YOU MUST BE TIRED. GOO!!!"></span>

	<div class="help">
		<ul>
			<li>
				<span title="thank you so much for playing the game. it means a lot! :D">
					hover for dev note
				</span>
			</li>
			<li>the game ends here. you're free to go touch grass now. :D</li>
			<li>Rockstar don't nuke me for just using the song please thanks</li>
		</ul>
	</div>
</div>

<style>
	.bg-video {
		position: fixed;
		inset: 0;
		width: 100vw;
		height: 100vh;
		object-fit: cover;
		z-index: 0;
		pointer-events: none;
	}

	.yt-hidden {
		position: fixed;
		width: 1px;
		height: 1px;
		opacity: 0;
		pointer-events: none;
		overflow: hidden;
	}

	.content {
		position: relative;
		z-index: 1;
	}

	.player-bar {
		display: inline-flex;
		align-items: center;
		gap: 0.75rem;
		padding: 0.65rem 1rem;
		background: rgba(15, 15, 15, 0.75);
		border: none;
		border-radius: 0.6rem;
		backdrop-filter: blur(6px);
	}

	.control-btn {
		background: rgba(255, 0, 0, 0.12);
		color: rgb(255, 0, 0);
		border: none;
		border-radius: 0.4rem;
		padding: 0.4rem 0.9rem;
		font-family: inherit;
		font-size: 1rem;
		cursor: pointer;
	}

	.control-btn:hover:not(:disabled) {
		background: rgba(255, 0, 0, 0.24);
	}

	.control-btn:disabled {
		opacity: 0.45;
		cursor: not-allowed;
	}

	.mute-btn {
		min-width: 4.2rem;
	}

	.volume-slider {
		width: 110px;
		accent-color: rgb(255, 0, 0);
		cursor: pointer;
	}

	.vol-label {
		min-width: 2.8rem;
		font-family: monospace;
		font-size: 0.95rem;
		color: aliceblue;
	}

	.status-note {
		margin-top: 0.75rem;
		font-size: 1rem;
		color: rgba(240, 248, 255, 0.8);
	}

	.status-note.error {
		color: #ff7b7b;
	}
</style>
