<script lang="ts">
	let showHook = $state(true);
	let hookText = 'Code makes data dance #WebDevMagic';

	function hideHook() {
		showHook = false;
	}

	function showHookAgain() {
		showHook = true;
	}
</script>

{#if showHook}
	<div class="tiktok-hook">
		<div class="hook-content">
			<h1 class="hook-text">{hookText}</h1>
			<div class="hook-subtitle">Interactive Data Flow Visualization</div>
			<div class="hook-description">Real-time network simulation with flowing data particles</div>
			<div class="hook-actions">
				<button class="hook-btn primary" onclick={hideHook}> Start Demo </button>
			</div>
		</div>
		<div class="hook-background"></div>
	</div>
{:else}
	<div class="demo-controls">
		<button class="demo-btn" onclick={showHookAgain}> 🎬 Show Hook </button>
	</div>
{/if}

<style>
	.tiktok-hook {
		position: fixed;
		top: 0;
		left: 0;
		width: 100%;
		height: 100vh;
		display: flex;
		align-items: center;
		justify-content: center;
		z-index: 1000;
		background: linear-gradient(135deg, #0f0f23 0%, #1a1a2e 50%, #16213e 100%);
	}

	.hook-background {
		position: absolute;
		top: 0;
		left: 0;
		width: 100%;
		height: 100%;
		background:
			radial-gradient(circle at 20% 50%, rgba(255, 105, 180, 0.1) 0%, transparent 50%),
			radial-gradient(circle at 80% 20%, rgba(0, 255, 255, 0.1) 0%, transparent 50%),
			radial-gradient(circle at 40% 80%, rgba(255, 105, 180, 0.05) 0%, transparent 50%);
		animation: backgroundPulse 4s ease-in-out infinite;
	}

	@keyframes backgroundPulse {
		0%,
		100% {
			opacity: 0.5;
		}
		50% {
			opacity: 1;
		}
	}

	.hook-content {
		text-align: center;
		z-index: 10;
		max-width: 800px;
		padding: 2rem;
	}

	.hook-text {
		font-size: 4rem;
		font-weight: bold;
		margin: 0 0 1rem 0;
		background: linear-gradient(45deg, #ff69b4, #00ffff, #ff69b4);
		background-size: 200% 200%;
		-webkit-background-clip: text;
		-webkit-text-fill-color: transparent;
		animation: gradientShift 3s ease-in-out infinite;
		text-shadow: 0 0 30px rgba(255, 105, 180, 0.5);
		line-height: 1.2;
	}

	@keyframes gradientShift {
		0%,
		100% {
			background-position: 0% 50%;
		}
		50% {
			background-position: 100% 50%;
		}
	}

	.hook-subtitle {
		font-size: 1.5rem;
		color: #00ffff;
		margin-bottom: 0.5rem;
		text-shadow: 0 0 15px rgba(0, 255, 255, 0.5);
		font-weight: 600;
	}

	.hook-description {
		font-size: 1.1rem;
		color: rgba(255, 255, 255, 0.8);
		margin-bottom: 2rem;
		line-height: 1.6;
	}

	.hook-actions {
		display: flex;
		gap: 1rem;
		justify-content: center;
		flex-wrap: wrap;
	}

	.hook-btn {
		padding: 1rem 2rem;
		border: none;
		border-radius: 12px;
		font-size: 1.1rem;
		font-weight: bold;
		cursor: pointer;
		transition: all 0.3s ease;
		text-transform: uppercase;
		letter-spacing: 1px;
		min-width: 180px;
	}

	.hook-btn.primary {
		background: linear-gradient(45deg, #ff69b4, #00ffff);
		color: white;
		box-shadow: 0 8px 25px rgba(255, 105, 180, 0.4);
	}

	.hook-btn.primary:hover {
		transform: translateY(-3px);
		box-shadow: 0 12px 35px rgba(255, 105, 180, 0.6);
	}

	.demo-controls {
		position: fixed;
		top: 2rem;
		right: 2rem;
		display: flex;
		gap: 1rem;
		align-items: center;
		z-index: 100;
		flex-wrap: wrap;
	}

	.demo-btn {
		padding: 0.75rem 1.5rem;
		background: rgba(255, 255, 255, 0.1);
		border: 1px solid rgba(255, 255, 255, 0.3);
		border-radius: 8px;
		color: white;
		cursor: pointer;
		transition: all 0.3s ease;
		backdrop-filter: blur(10px);
		font-weight: 500;
	}

	.demo-btn:hover {
		background: rgba(255, 255, 255, 0.2);
		transform: translateY(-2px);
	}

	@media (max-width: 768px) {
		.hook-text {
			font-size: 2.5rem;
		}

		.hook-subtitle {
			font-size: 1.2rem;
		}

		.hook-actions {
			flex-direction: column;
			align-items: center;
		}

		.hook-btn {
			width: 100%;
			max-width: 300px;
		}

		.demo-controls {
			top: 1rem;
			right: 1rem;
			flex-direction: column;
			align-items: stretch;
		}
	}
</style>
