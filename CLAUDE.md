# CLAUDE.md

## Project Overview

Construction equipment rental web application with voice ordering powered by ElevenLabs Conversational AI. Users speak to an AI agent to place orders for construction equipment (excavators, cranes, bulldozers, etc.), and admins manage orders through a dashboard.

## Repository Structure

```
/
├── construction-rental.jsx      # React component for integration into existing React projects
├── construction-rental-demo.html # Standalone HTML demo (runs directly in browser)
├── README.md                     # Project documentation (Japanese)
├── AGENT_SETUP.md                # ElevenLabs agent configuration guide (Japanese)
└── CLAUDE.md                     # This file
```

There are only two source files. `construction-rental-demo.html` is a self-contained version with all dependencies loaded via CDN. `construction-rental.jsx` is the same component for use in React projects with npm-installed dependencies.

## Tech Stack

- **React 18** - UI framework (functional components with hooks)
- **Tailwind CSS** - Utility-first styling (loaded via CDN in demo)
- **ElevenLabs Conversational AI SDK** - Voice agent integration
- **Lucide React** - Icon library
- **Babel Standalone** - JSX transpilation in the HTML demo

## Build & Run

There is no build system, package.json, or npm setup. The project is designed for direct browser execution.

### Running the demo

Serve the HTML file with any static server:

```bash
# Python
python3 -m http.server 8080

# Node.js
npx serve .
```

Then open `http://localhost:8080/construction-rental-demo.html` in a browser.

### React integration

Import `construction-rental.jsx` into an existing React project. Required npm dependencies in the host project:

- `react` / `react-dom` (v18+)
- `lucide-react`
- `@11labs/client`
- Tailwind CSS configured

## Testing

No test framework or test files exist. Testing is manual via browser UI.

## Linting & Formatting

No linting or formatting tools are configured (no ESLint, Prettier, or editorconfig).

## Code Conventions

- **Language**: User-facing text is in Japanese; code identifiers use English
- **Components**: Functional React components with hooks (`useState`, `useEffect`, `useRef`)
- **Naming**: camelCase for JS variables/functions, kebab-case for CSS classes
- **Styling**: Tailwind utility classes with inline `<style>` blocks for animations
- **Theme**: Dark background (zinc-900/800), orange accents (amber-500/orange-600), construction motifs
- **Storage**: `window.storage` API with `order:` prefix keys and timestamp-based IDs
- **Error handling**: try-catch around async operations with console logging

## Architecture

The app has two views toggled by a nav button:

1. **UserView** - Voice ordering interface. Connects to ElevenLabs agent, receives structured order metadata via `onMetadata` callback, and saves orders.
2. **AdminView** - Dashboard with stats cards, order filtering by status, and status update controls.

State is managed with React hooks at the top-level `ConstructionRentalApp` component. Orders persist through `window.storage`.

### Data Flow

User clicks start -> ElevenLabs agent connects -> user speaks order details -> agent sends metadata JSON -> `saveOrder()` persists to storage -> UI shows confirmation.

### ElevenLabs Agent

Agent ID: `agent_8901kdnrdyhtfx7ahkhc3qy4xd1f` (configured in `AGENT_SETUP.md`). The agent collects equipment type, rental duration, delivery location, operator need, and insurance preference, then emits a metadata JSON payload.

## Key External References

- ElevenLabs Conversational AI docs: https://elevenlabs.io/docs
- Tailwind CSS: https://tailwindcss.com/docs
- Lucide icons: https://lucide.dev
