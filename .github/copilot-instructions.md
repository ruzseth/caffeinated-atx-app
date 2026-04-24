# Angular 19 Project - Copilot Instructions

## Project Overview
- **Framework**: Angular 19
- **Styling**: SCSS
- **Routing**: Enabled
- **Standalone Components**: Yes
- **SSR**: Disabled

## Development Commands

| Command | Description |
|---------|-------------|
| `npm start` | Start development server (http://localhost:4200) |
| `npm run build` | Build for production |
| `npm run watch` | Watch mode for development |

## Project Structure
```
src/
├── app/
│   ├── app.component.ts    # Root component
│   ├── app.component.html  # Root template
│   ├── app.component.scss  # Root styles
│   ├── app.config.ts       # App configuration
│   └── app.routes.ts       # Route definitions
├── main.ts                 # Bootstrap
├── index.html              # HTML entry
└── styles.scss             # Global styles
```

## Notes
- Dev server runs at http://localhost:4200
- Use `ng generate component <name>` to create new components
- Use `ng generate service <name>` to create new services