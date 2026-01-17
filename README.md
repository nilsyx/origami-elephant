# 🐘 Modular Origami Elephant Designer

An interactive web-based tool for designing modular origami elephants with real-time 3D visualization, customizable folding patterns, and connection systems.

![Origami Elephant Designer](https://img.shields.io/badge/version-5.0-blue) ![License](https://img.shields.io/badge/license-MIT-green)

## ✨ Features

### 🎨 Module Design
- **6 Body Parts**: Legs (×4), Body, Head, Trunk, Ears (×2), Tail
- **6 Shape Types**: Cylinder, Cone, Box, Ellipsoid, Sphere, Flat
- **4 Folding Patterns**: Kresling, Miura-ori, Yoshimura, Accordion
- **Customizable Dimensions**: Radius, height, width, depth, segments, sides

### 🔗 Connection System
- **Socket Connections**: Legs → Body (with flanges)
- **Sleeve Connections**: Head/Trunk/Tail (with overlap zones)
- **Hinge Connections**: Ears → Head (living hinges)
- Adjustable parameters: flange size, overlap length, tolerance, taper angle

### 🖥️ 3D Visualization
- Real-time rendering with proper geometry for each shape
- Drag to rotate, scroll to zoom
- View modes: Assembled, Exploded, Connections
- Toggle: Labels, Connection lines, Zones, Fold patterns
- Animated folding simulation

### 💾 Save/Load System
- Save designs to browser localStorage
- Export/Import `.elephant` files for sharing
- Auto-restore last design on load

### 📐 Pattern Generation
- Flat pattern preview with fold lines
- Connection geometry (flanges, overlaps)
- SVG export for fabrication

## 🚀 Live Demo

**[Try it now on Vercel →](https://origami-elephant.vercel.app)**

## 🛠️ Local Development

No build step required! Just serve the HTML file:

```bash
# Clone the repository
git clone https://github.com/YOUR_USERNAME/origami-elephant.git
cd origami-elephant

# Serve locally (choose one)
python -m http.server 8000
# or
npx serve
# or just open index.html in your browser
```

## 📁 Project Structure

```
origami-elephant/
├── index.html      # Main application (single file)
├── README.md       # This file
├── LICENSE         # MIT License
└── vercel.json     # Vercel deployment config
```

## 🎯 Usage

1. **Select a module** from the grid (Leg, Body, Head, etc.)
2. **Choose shape & pattern** from dropdowns
3. **Adjust dimensions** with sliders
4. **Switch to Connections tab** to configure joints
5. **Use the fold slider** to preview compression
6. **Save your design** with 💾 button
7. **Export patterns** as SVG for cutting

## 🔧 Technology

- Pure HTML/CSS/JavaScript (no frameworks)
- Canvas 2D for 3D rendering
- localStorage for persistence
- Single-file architecture (~1200 lines)

## 📝 File Format

Designs are saved as `.elephant` JSON files:

```json
{
  "name": "My Elephant",
  "version": 5,
  "created": "2025-01-17T12:00:00.000Z",
  "modules": {
    "leg": { "shape": "cylinder", "pattern": "kresling", ... },
    "body": { "shape": "ellipsoid", "pattern": "miura", ... }
  },
  "connections": {
    "leg-body": { "type": "socket", "p": { "flangeW": 3, ... } }
  }
}
```

## 🤝 Contributing

Contributions welcome! Ideas for improvements:
- [ ] More animal templates (giraffe, dinosaur, etc.)
- [ ] Undo/redo system
- [ ] More folding patterns
- [ ] Assembly instructions generator
- [ ] Print-ready PDF export

## 📄 License

MIT License - feel free to use, modify, and share!

## 🙏 Acknowledgments

- Inspired by origami masters like Robert Lang and Tomoko Fuse
- Folding patterns based on classic origami engineering techniques
