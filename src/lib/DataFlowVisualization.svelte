<script lang="ts">
	import { onMount, onDestroy } from 'svelte';

	let container: HTMLDivElement;
	let p5Instance: any;

	interface Node {
		x: number;
		y: number;
		vx: number;
		vy: number;
		size: number;
		energy: number;
	}

	interface Connection {
		n1: number;
		n2: number;
		strength: number;
	}

	let nodes: Node[] = [];
	let connections: Connection[] = [];
	let animationSpeed = 1;
	let nodeCount = 12;
	let connectionDensity = 0.3;
	let isRunning = true;

	function createNodes() {
		nodes = [];
		for (let i = 0; i < nodeCount; i++) {
			nodes.push({
				x: Math.random() * 800,
				y: Math.random() * 600,
				vx: (Math.random() - 0.5) * 2,
				vy: (Math.random() - 0.5) * 2,
				size: Math.random() * 6 + 4,
				energy: Math.random() * 100
			});
		}
	}

	function createConnections() {
		connections = [];
		for (let i = 0; i < nodes.length; i++) {
			for (let j = i + 1; j < nodes.length; j++) {
				if (Math.random() < connectionDensity) {
					const distance = Math.sqrt(
						Math.pow(nodes[i].x - nodes[j].x, 2) + Math.pow(nodes[i].y - nodes[j].y, 2)
					);
					if (distance < 200) {
						connections.push({
							n1: i,
							n2: j,
							strength: Math.max(0, 1 - distance / 200)
						});
					}
				}
			}
		}
	}

	function updateNodes() {
		nodes.forEach((node) => {
			node.x += node.vx * animationSpeed;
			node.y += node.vy * animationSpeed;
			node.energy += (Math.random() - 0.5) * 2;
			node.energy = Math.max(0, Math.min(100, node.energy));

			// Bounce off edges
			if (node.x < 0 || node.x > 800) {
				node.vx *= -1;
				node.x = Math.max(0, Math.min(800, node.x));
			}
			if (node.y < 0 || node.y > 600) {
				node.vy *= -1;
				node.y = Math.max(0, Math.min(600, node.y));
			}
		});
	}

	onMount(() => {
		// Load p5.js from CDN to avoid SSR issues
		const script = document.createElement('script');
		script.src = 'https://cdnjs.cloudflare.com/ajax/libs/p5.js/1.7.0/p5.min.js';
		script.onload = () => {
			const sketch = (p: any) => {
				p.setup = () => {
					p.createCanvas(800, 600);
					p.background(20, 20, 30);
					createNodes();
					createConnections();
				};

				p.draw = () => {
					if (!isRunning) return;

					// Subtle fade effect
					p.fill(20, 20, 30, 30);
					p.noStroke();
					p.rect(0, 0, 800, 600);

					// Update nodes
					updateNodes();

					// Draw connections
					p.strokeWeight(1);
					connections.forEach((conn) => {
						const n1 = nodes[conn.n1];
						const n2 = nodes[conn.n2];
						const distance = Math.sqrt(Math.pow(n1.x - n2.x, 2) + Math.pow(n1.y - n2.y, 2));

						if (distance < 200) {
							const alpha = (1 - distance / 200) * conn.strength * 150;
							const energyFlow = (n1.energy + n2.energy) / 2;

							// Create flowing effect
							const flowOffset = (p.frameCount * 0.02) % 1;
							p.stroke(0, 255, 255, alpha);
							p.line(n1.x, n1.y, n2.x, n2.y);

							// Add flowing particles along connections
							if (energyFlow > 50) {
								p.stroke(255, 105, 180, alpha * 0.8);
								const particleX = p.lerp(n1.x, n2.x, flowOffset);
								const particleY = p.lerp(n1.y, n2.y, flowOffset);
								p.point(particleX, particleY);
							}
						}
					});

					// Draw nodes
					nodes.forEach((node) => {
						// Glowing effect
						const glowSize = node.size + node.energy / 20;
						p.fill(255, 105, 180, 200);
						p.noStroke();
						p.circle(node.x, node.y, glowSize);

						// Inner core
						p.fill(255, 255, 255, 255);
						p.circle(node.x, node.y, node.size * 0.6);

						// Energy indicator
						if (node.energy > 70) {
							p.fill(0, 255, 255, node.energy);
							p.circle(node.x, node.y, 2);
						}
					});

					// Add some floating data particles
					if (p.frameCount % 30 === 0) {
						p.fill(255, 255, 255, 100);
						p.noStroke();
						p.circle(Math.random() * 800, Math.random() * 600, 2);
					}
				};
			};

			p5Instance = new (window as any).p5(sketch, container);
		};
		document.head.appendChild(script);
	});

	onDestroy(() => {
		if (p5Instance) {
			p5Instance.remove();
		}
	});

	function resetVisualization() {
		createNodes();
		createConnections();
	}

	function toggleAnimation() {
		isRunning = !isRunning;
	}
</script>

<div class="visualization-container">
	<div class="controls">
		<button on:click={toggleAnimation} class="control-btn">
			{isRunning ? '⏸️ Pause' : '▶️ Play'}
		</button>
		<button on:click={resetVisualization} class="control-btn"> 🔄 Reset </button>
		<div class="slider-group">
			<label for="speed">Speed: {animationSpeed.toFixed(1)}x</label>
			<input
				id="speed"
				type="range"
				min="0.1"
				max="3"
				step="0.1"
				bind:value={animationSpeed}
				class="slider"
			/>
		</div>
		<div class="slider-group">
			<label for="nodes">Nodes: {nodeCount}</label>
			<input
				id="nodes"
				type="range"
				min="5"
				max="20"
				step="1"
				bind:value={nodeCount}
				on:change={resetVisualization}
				class="slider"
			/>
		</div>
		<div class="slider-group">
			<label for="connections">Connections: {Math.round(connectionDensity * 100)}%</label>
			<input
				id="connections"
				type="range"
				min="0.1"
				max="0.8"
				step="0.1"
				bind:value={connectionDensity}
				on:change={resetVisualization}
				class="slider"
			/>
		</div>
	</div>

	<div class="visualization-wrapper">
		<div bind:this={container} class="p5-canvas"></div>
		<div class="overlay-text">
			<h2>Interactive Data Flow Network</h2>
			<p>Real-time visualization of connected data nodes</p>
		</div>
	</div>
</div>

<style>
	.visualization-container {
		display: flex;
		gap: 2rem;
		padding: 2rem;
		min-height: 100vh;
		background: linear-gradient(135deg, #0f0f23 0%, #1a1a2e 50%, #16213e 100%);
		color: white;
		font-family: 'Courier New', monospace;
	}

	.controls {
		display: flex;
		flex-direction: column;
		gap: 1rem;
		min-width: 200px;
		padding: 1rem;
		background: rgba(255, 255, 255, 0.05);
		border-radius: 12px;
		backdrop-filter: blur(10px);
		border: 1px solid rgba(255, 255, 255, 0.1);
	}

	.control-btn {
		padding: 0.75rem 1rem;
		background: linear-gradient(45deg, #ff69b4, #00ffff);
		border: none;
		border-radius: 8px;
		color: white;
		font-weight: bold;
		cursor: pointer;
		transition: all 0.3s ease;
		text-transform: uppercase;
		letter-spacing: 1px;
	}

	.control-btn:hover {
		transform: translateY(-2px);
		box-shadow: 0 8px 25px rgba(255, 105, 180, 0.4);
	}

	.slider-group {
		display: flex;
		flex-direction: column;
		gap: 0.5rem;
	}

	.slider-group label {
		font-size: 0.9rem;
		color: #00ffff;
		font-weight: bold;
	}

	.slider {
		width: 100%;
		height: 6px;
		background: rgba(255, 255, 255, 0.1);
		border-radius: 3px;
		outline: none;
		-webkit-appearance: none;
	}

	.slider::-webkit-slider-thumb {
		-webkit-appearance: none;
		width: 20px;
		height: 20px;
		background: linear-gradient(45deg, #ff69b4, #00ffff);
		border-radius: 50%;
		cursor: pointer;
		box-shadow: 0 0 10px rgba(255, 105, 180, 0.5);
	}

	.visualization-wrapper {
		position: relative;
		flex: 1;
		border-radius: 12px;
		overflow: hidden;
		box-shadow: 0 20px 40px rgba(0, 0, 0, 0.3);
	}

	.p5-canvas {
		width: 100%;
		height: 600px;
		border-radius: 12px;
	}

	.overlay-text {
		position: absolute;
		top: 2rem;
		left: 2rem;
		z-index: 10;
		pointer-events: none;
	}

	.overlay-text h2 {
		font-size: 2rem;
		margin: 0;
		background: linear-gradient(45deg, #ff69b4, #00ffff);
		-webkit-background-clip: text;
		-webkit-text-fill-color: transparent;
		text-shadow: 0 0 20px rgba(255, 105, 180, 0.5);
	}

	.overlay-text p {
		margin: 0.5rem 0 0 0;
		color: rgba(255, 255, 255, 0.8);
		font-size: 1.1rem;
	}

	@media (max-width: 768px) {
		.visualization-container {
			flex-direction: column;
			padding: 1rem;
		}

		.controls {
			flex-direction: row;
			flex-wrap: wrap;
			min-width: auto;
		}

		.overlay-text h2 {
			font-size: 1.5rem;
		}
	}
</style>
