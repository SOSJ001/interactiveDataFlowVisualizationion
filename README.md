# Interactive Data Flow Visualization

A real-time data visualization featuring glowing network nodes, flowing particles, and smooth animations. Built with SvelteKit and p5.js.

![Demo](./src/lib/photo/interractiveDataFlow.png)

## Features

- **Real-time Animation** - Smooth particle systems and flowing connections
- **Interactive Controls** - Adjust speed, node count, and connection density
- **Responsive Design** - Works on desktop and mobile
- **Customizable** - Change colors, speeds, and patterns
- **Modern Stack** - SvelteKit + p5.js + TypeScript

## Tech Stack

- **Framework**: SvelteKit
- **Graphics**: p5.js
- **Styling**: Tailwind CSS + Custom CSS
- **Language**: TypeScript

## Quick Start

```bash
npm install
npm run dev
```

Open `http://localhost:5174/` to see the visualization.

## How It Works

The visualization creates a network of connected nodes that move around the canvas. Each node has:

- Random movement patterns
- Energy levels that affect their glow
- Connections to nearby nodes
- Flowing particles along connections

## Controls

- **Speed**: Adjust animation speed from 0.1x to 3x
- **Nodes**: Change the number of nodes (5-20)
- **Connections**: Modify connection density (10%-80%)

## Customization

### Colors

- **Primary**: Cyan (#00ffff)
- **Secondary**: Pink (#ff69b4)
- **Background**: Dark gradient (#0f0f23 to #16213e)

### Animation Settings

- **Speed**: 0.1x to 3x
- **Nodes**: 5 to 20
- **Connections**: 10% to 80% density

## Code Example

Here's the main visualization code:

```javascript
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

        // Draw connections with flowing particles
        p.strokeWeight(1);
        connections.forEach((conn) => {
            const n1 = nodes[conn.n1];
            const n2 = nodes[conn.n2];
            const distance = Math.sqrt(Math.pow(n1.x - n2.x, 2) + Math.pow(n1.y - n2.y, 2));

            if (distance < 200) {
                const alpha = (1 - distance / 200) * conn.strength * 150;
                const flowOffset = (p.frameCount * 0.02) % 1;
                p.stroke(0, 255, 255, alpha);
                p.line(n1.x, n1.y, n2.x, n2.y);
            }
        });
    };
};
```

## Deployment

### Build for Production

```bash
npm run build
npm run preview
```

### Deploy to Vercel

```bash
vercel --prod
```

### Deploy to Netlify

Connect your GitHub repository to Netlify for automatic deployments.

## Mobile Support

Works on:

- iPhone (all sizes)
- Android devices
- Tablets
- Desktop browsers

## License

MIT License - feel free to use and modify as needed.

---

**Enjoy exploring the data flow!**
