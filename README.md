# Virtual Museum World

A remixable virtual museum experience built for the Meta Horizon Creator Competition – Open Source Champions 2025.

## Features

- 🏛️ **Immersive Museum Experience**: Navigate through gallery rooms with interactive artwork displays
- 🎨 **Interactive Painting Panels**: PaintingInfoPanelWithVoiceover component with accessibility features
- 📱 **Cross-Platform Optimized**: 30fps mobile, 72fps VR performance targets
- ♿ **WCAG AA Compliant**: Full accessibility support with captions and screen reader compatibility
- 🔧 **Fully Remixable**: Open-source architecture for easy customization and extension
- 🎯 **Tutorial System**: Built-in onboarding and mini-challenge guides

## Performance Budget

- **Mobile Target**: 30 FPS
- **VR Target**: 72 FPS  
- **Max Texture Resolution**: 1024px
- **Max Concurrent Audio**: 2 sources
- **Max Room Instances**: 3 concurrent

## Quick Start

```bash
npm install
npm run build
npm test
```

## Project Structure

```
src/
├── types/           # TypeScript interfaces and type definitions
├── components/      # Reusable VR components
├── data/           # Data models and state management
└── utils/          # Validation and utility functions
```

## License

MIT - Built for open source remixing and community contribution.