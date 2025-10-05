# Next.js Boilerplate Template

A modern Next.js 15 boilerplate with TypeScript, SCSS architecture, Tailwind CSS, and custom font integration.

## Features

- **Next.js 15.2.0** with App Router
- **React 19** with TypeScript
- **Tailwind CSS 4** for utility-first styling
- **SCSS Architecture** with organized file structure
- **Custom Fonts** - Satoshi font family (Regular, Medium, Bold, Black)
- **Google Fonts** - Anton font integration
- **Lucide React** icons
- **Turbopack** for faster development builds
- **include-media** for responsive breakpoint management

## Project Structure

```
src/
├── app/
│   ├── (main)/
│   │   ├── page.tsx          # Homepage
│   │   └── about/
│   │       └── page.tsx      # About page
│   ├── css/
│   │   ├── globals.css       # Tailwind CSS imports
│   │   └── custom_fonts.css  # Custom font declarations
│   ├── scss/
│   │   ├── main.scss         # Main SCSS entry point
│   │   ├── utils/
│   │   │   ├── _baseUtils.scss
│   │   │   ├── reset.scss
│   │   │   ├── configs.scss
│   │   │   ├── layout.scss
│   │   │   ├── functions.scss
│   │   │   ├── breakpoints.scss
│   │   │   ├── mixins.scss
│   │   │   └── wrapper.scss
│   │   ├── components/
│   │   │   ├── _baseComponents.scss
│   │   │   └── buttons.scss
│   │   ├── templates/
│   │   │   ├── _baseTemplates.scss
│   │   │   ├── header.scss
│   │   │   └── footer.scss
│   │   └── blocks/
│   │       ├── _baseBlocks.scss
│   │       └── hero.scss
│   ├── layout.tsx            # Root layout with header/footer
│   └── favicon.ico
└── public/
    └── fonts/
        └── Satoshi-*.woff2   # Custom font files
```

## SCSS Architecture

The SCSS is organized using the **@use** module system (not deprecated @import):

- **utils/** - Variables, functions, mixins, resets, layouts
- **components/** - Reusable UI components (buttons, cards, etc.)
- **templates/** - Layout templates (header, footer, etc.)
- **blocks/** - Page-specific blocks (hero sections, etc.)

### Responsive Breakpoints

Configured breakpoints using include-media:
- `phone-xsmall`: 320px
- `phone-small`: 425px
- `phone-medium`: 600px
- `phone`: 768px
- `tablet`: 1024px
- `desktop-small`: 1200px
- `desktop-medium`: 1440px
- `desktop-mlarge`: 1600px
- `desktop-large`: 1800px
- `desktop-xlarge`: 1920px
- `desktop-max`: 2000px

## Getting Started

### Installation

```bash
npm install
```

### Development

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) to view the app.

The app uses **Turbopack** for faster development builds.

### Build

```bash
npm run build
```

### Production

```bash
npm start
```

### Linting

```bash
npm run lint
```

## Configuration

### Custom Fonts

The Satoshi font family is included with the following weights:
- Regular (400)
- Medium (500)
- Bold (700)
- Black (900)

Fonts are loaded via `custom_fonts.css` with `font-display: swap` for optimal performance.

### CSS Variables

Defined in `src/app/scss/utils/configs.scss`:

```scss
:root {
  // Colors
  --white: #FFFFFF;
  --mirage: #171E2E;
  --ebony-clay: #202737;
  --greenish-yellow: #D7FB00;

  // Fonts
  --base-font-family: "Satoshi", sans-serif;
  --heading-font-family: "Anton", sans-serif;
}
```

### TypeScript Paths

Configured with `@/*` alias pointing to `./src/*` for clean imports:

```typescript
import Component from '@/app/components/Component'
```

## Tech Stack

- **Framework**: Next.js 15.2.0
- **React**: 19.0.0
- **TypeScript**: 5.x
- **Styling**: Tailwind CSS 4 + SCSS
- **Icons**: Lucide React
- **Fonts**: Next.js Font Optimization
- **Dev Tools**: ESLint, Turbopack

## License

MIT
