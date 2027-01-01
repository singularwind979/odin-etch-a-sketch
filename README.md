# Etch-a-Sketch

A browser Etch-a-Sketch, built as my solution to [The Odin Project's Etch-a-Sketch project](https://www.theodinproject.com/lessons/foundations-etch-a-sketch).

## Tech stack

- HTML5
- CSS3
- TypeScript, compiled to ES modules with `tsc`

## Getting started

Install dependencies and compile the TypeScript sources:

```bash
npm install
npm run build   # compile src/ into dist/
```

For development, recompile on change:

```bash
npm run dev
```

## Scripts

- `npm run dev` — compile TypeScript and watch for changes
- `npm run build` — clean `dist/` and compile TypeScript
- `npm run clean` — remove `dist/`
- `npm run type` — type-check without emitting
- `npm run lint` / `npm run lint:fix` — run ESLint
- `npm run format` / `npm run format:fix` — check or apply Prettier (TypeScript/JavaScript only)
- `npm run check` — run type, lint, and format checks
- `npm run fix` — apply lint and format fixes

## Project structure

```text
.
├── index.html        # Page entry point
├── styles/
│   ├── entry.css     # Stylesheet entry point
│   ├── tokens.css    # Design tokens
│   ├── elements.css  # Default styles for bare HTML elements
│   ├── fonts.css     # Font-face declarations
│   ├── icons.css     # Icon classes
│   └── utilities.css # Utility classes for color, typography, box, and layout
├── assets/
│   ├── ui/
│   │   ├── fonts/    # Font files
│   │   └── icons/    # Icon files
│   └── media/
│       ├── images/   # Image files
│       └── videos/   # Video files
├── src/
│   └── index.ts      # TypeScript entry point
├── dist/
├── tsconfig.json
└── package.json
```

## Status

Scaffolded from a hand-authored HTML/CSS/TypeScript starter. The grid and drawing behavior have not been implemented yet.

## License

ISC
