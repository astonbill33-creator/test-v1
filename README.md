# DnD Virtual Tabletop

A virtual tabletop web application for playing Dungeons & Dragons online, inspired by Roll20's UI/UX design.

![DnD VTT Screenshot](./screenshot.png)

## 🎮 Features

### Current (Frontend)
- **Interactive Tabletop** - Pan, zoom, and interact with the game canvas
- **Token System** - Drag-and-drop tokens with snap-to-grid functionality
- **Layer System** - Switch between Map, Objects, and GM layers
- **Left Toolbox** - Drawing tools, ruler, dice roller, turn tracker
- **Right Sidebar** with multiple tabs:
  - 💬 **Chat** - Real-time messaging with dice roll formatting
  - 📖 **Journal** - Character sheets and handouts
  - 🖼️ **Art Library** - Asset management with drag-and-drop
  - 📚 **Compendium** - Rules reference
  - 🎵 **Jukebox** - Background music and sound effects
  - ⚙️ **Settings** - Display, grid, and audio preferences
- **Page Toolbar** - Quick switching between game maps
- **Player Bar** - Player avatars and video/mic controls

### Planned (Backend)
- Real-time multiplayer via Socket.io
- User authentication
- Game session management
- Character sheet persistence
- Asset storage

## 🛠️ Tech Stack

### Frontend
- **React 18** - UI framework
- **TypeScript** - Type safety
- **Vite** - Build tool
- **Zustand** - State management
- **Konva.js / React-Konva** - Canvas rendering
- **Lucide React** - Icons

### Backend (Placeholder)
- **Node.js + Express** - REST API
- **Socket.io** - Real-time communication
- **TypeScript** - Type safety

## 📁 Project Structure

```
dnd/
├── frontend/
│   ├── src/
│   │   ├── components/
│   │   │   ├── layout/      # AppShell, PageToolbar, PlayerBar
│   │   │   ├── toolbox/     # Left toolbar
│   │   │   ├── sidebar/     # Right panel tabs
│   │   │   ├── canvas/      # Tabletop/map
│   │   │   ├── modals/      # Popups (TBD)
│   │   │   └── common/      # Shared components
│   │   ├── hooks/           # Custom React hooks
│   │   ├── stores/          # Zustand state
│   │   ├── types/           # TypeScript types
│   │   ├── utils/           # Helpers
│   │   └── styles/          # Global CSS
│   └── ...
│
├── backend/
│   ├── src/
│   │   ├── routes/          # API routes (TBD)
│   │   ├── controllers/     # Business logic (TBD)
│   │   ├── models/          # Data models (TBD)
│   │   └── index.ts         # Entry point
│   └── ...
│
└── README.md
```

## 🚀 Getting Started

### Prerequisites
- Node.js 18+
- npm or yarn

### Frontend Development

```bash
cd frontend
npm install
npm run dev
```

Open [http://localhost:5173](http://localhost:5173)

### Backend Development

```bash
cd backend
npm install
npm run dev
```

API runs on [http://localhost:3001](http://localhost:3001)

## ⌨️ Keyboard Shortcuts

| Key | Action |
|-----|--------|
| `S` | Select Tool |
| `D` | Drawing Tool |
| `M` | Measure/Ruler |
| `F` | Fog of War |
| `+` | Zoom In |
| `-` | Zoom Out |
| `0` | Reset Zoom |

## 🎨 Design

The UI is inspired by Roll20's virtual tabletop with a modern dark theme.

**Color Palette:**
- Background: `#1a1a1a`
- Accent Blue: `#4a90d9`
- Accent Red: `#d94a4a`

## 📝 License

This project is for educational purposes only.

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch
3. Commit your changes
4. Push to the branch
5. Open a Pull Request
