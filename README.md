<div align="center">

<img src="./public/brand/logo.png" alt="CompoDex UI" width="480" />

# CompoDex UI

A [shadcn/ui](https://ui.shadcn.com) component registry for building Pokémon interfaces. It includes components for types, sprites, cards, stats, search, and filtering.

[![Next.js](https://img.shields.io/badge/Next.js-16-black?logo=next.js)](https://nextjs.org)
[![React](https://img.shields.io/badge/React-19-149eca?logo=react)](https://react.dev)
[![TypeScript](https://img.shields.io/badge/TypeScript-5-3178c6?logo=typescript)](https://www.typescriptlang.org)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind-4-38bdf8?logo=tailwindcss)](https://tailwindcss.com)
[![shadcn/ui](https://img.shields.io/badge/shadcn-registry-000)](https://ui.shadcn.com)

[**Documentation**](https://compodex.netlify.app/docs/introduction) · [**Live Demo**](https://compodex.netlify.app/pokedex) · [**Components**](https://compodex.netlify.app/docs/components/pokemon-badge)

</div>

<p align="center">
  <img src="./public/brand/hero.png" alt="CompoDex UI — Pokédex demo" width="100%" />
</p>

---

## Why CompoDex?

> **This is not a Pokédex. It is the foundation for building Pokémon applications.**

Most Pokémon projects start the same way: fetching data from PokéAPI, building cards, rendering sprites, wiring up search, and repeating the same UI patterns across every app. As projects grow, you end up rewriting the same components and maintaining inconsistent interfaces across codebases.

CompoDex solves this with a set of composable, Pokémon-aware primitives:

- 🎯 **Pokémon-First** — Components understand domain concepts: types, sprites, IDs, and base stats.
- 🧩 **Composition** — Small, reusable building blocks with a shared, predictable API.
- 📖 **Open Code** — You install the real source. Read it, customize it, own it.
- 🛠️ **Developer Experience** — TypeScript-first, consistent patterns, Tailwind-ready.

---

## Installation

CompoDex is distributed as a [shadcn registry](https://ui.shadcn.com/docs/registry). Add any component to your own project into an existing shadcn project with Tailwind CSS. Add the CompoDex namespace to the `registries` field in your project's `components.json`:

```json
{
  "registries": {
    "@compodex": "https://compodex.netlify.app/r/{name}.json"
  }
}
```

Keep any existing registry entries. Then run the commands for the components you want to install.

```bash
# Add the Pokémon type color theme (recommended first)
pnpm dlx shadcn@latest add @compodex/pokemon-type-colors

# Add components
pnpm dlx shadcn@latest add @compodex/badge-type
pnpm dlx shadcn@latest add @compodex/pokemon-sprite
pnpm dlx shadcn@latest add @compodex/pokemon-card
pnpm dlx shadcn@latest add @compodex/pokemon-stat
pnpm dlx shadcn@latest add @compodex/pokedex
```

> Components that depend on the theme (badges, cards, stats) pull `@compodex/pokemon-type-colors` automatically.

### Usage

```tsx
import { PokemonBadgeType } from "@/components/compodex/ui/badge-type";
import { PokemonCard } from "@/components/compodex/ui/pokemon-card";

export function Charizard() {
  return (
    <PokemonCard type="fire" secondary="flying">
      <PokemonBadgeType type="fire">Fire</PokemonBadgeType>
      <PokemonBadgeType type="flying" variant="soft">Flying</PokemonBadgeType>
    </PokemonCard>
  );
}
```

---

## Components

| Component | Description |
| --- | --- |
| **Pokemon Type Colors** | A theme that adds `--color-type-*` tokens for all 20+ Pokémon types, generating utilities like `bg-type-fire`, `text-type-grass`, `border-type-water`. |
| **Badge Type** | A badge displaying a Pokémon type with per-type colors and `solid`, `soft`, `outline`, and `ghost` variants. |
| **Pokemon Card** | A card surface tinted by primary/secondary types, with gradient dual-type backgrounds. |
| **Pokemon Sprite** | An avatar-style sprite with image, fallback, badge, group, and group-count parts. |
| **Pokemon Stat** | Base-stat rows (HP, Attack, Defense…) on shadcn `Field` + `Progress`, with per-stat colors and composable parts. |
| **Pokedex** | Controllable Pokédex primitives: search, domain filters, incremental pagination, `renderItem` collections, empty state, and counts. Bring your own data. |

---

## The Pokédex block in action

The [live demo](https://compodex.netlify.app/pokedex) combines search, type filters, incremental pagination, and data fetching.

---

## Local development

This repository is both the **component library** and its **documentation site** (Next.js 16 + Turbopack + MDX).

### Requirements

- Node.js **20.9+**
- [pnpm](https://pnpm.io)

### Setup

```bash
pnpm install   # install dependencies
pnpm dev       # start dev server at http://localhost:3000
```

### Scripts

| Script | Description |
| --- | --- |
| `pnpm dev` | Development server (Turbopack). |
| `pnpm build` | Production build. |
| `pnpm start` | Serve the production build. |
| `pnpm lint` | Lint with ESLint. |
| `pnpm typecheck` | Type-check with TypeScript. |
| `pnpm format` | Format with Prettier. |
| `pnpm registry:build` | Build the shadcn registry from `registry.json`. |

---

## Project structure

```
compo-dex/
├── app/(www)/              # Docs site + Pokédex demo routes
│   ├── docs/               # MDX-powered documentation
│   └── pokedex/            # Live Pokédex demo
├── components/
│   ├── compodex/ui/        # 📦 The published components (the registry source)
│   ├── compodex/blocks/    # Higher-level composed blocks
│   ├── demo/               # Demos rendered inside the docs
│   └── ui/                 # Base shadcn/ui primitives
├── content/docs/           # MDX documentation content
├── lib/                    # Registry, content & site configuration
├── public/r/               # Built registry JSON (served to shadcn CLI)
└── registry.json           # Registry manifest (source of truth)
```

---

## Tech stack

- **[Next.js 16](https://nextjs.org)** (App Router, Turbopack)
- **[React 19](https://react.dev)** & **[TypeScript](https://www.typescriptlang.org)**
- **[Tailwind CSS 4](https://tailwindcss.com)** with `class-variance-authority`
- **[shadcn/ui](https://ui.shadcn.com)** registry distribution
- **[Radix UI](https://www.radix-ui.com)** / **[Base UI](https://base-ui.com)** primitives
- **[Framer Motion](https://www.framer.com/motion/)** for animation
- **[MDX](https://mdxjs.com)** for documentation
- **[pokenode-ts](https://github.com/Gabb-c/pokenode-ts)** for PokéAPI typing

---

## Contributing

Contributions are welcome! To add or modify a component:

1. Create the component in `components/compodex/ui/`.
2. Register it in `registry.json`.
3. Run `pnpm registry:build` to regenerate `public/r/*.json`.
4. Add documentation under `content/docs/components/`.

Please run `pnpm lint` and `pnpm typecheck` before opening a PR.

---

## License

The CompoDex source code is released under the [MIT License](./LICENSE).

### Trademark disclaimer

"Pokémon" and all Pokémon character names are trademarks of Nintendo, Game Freak, and The Pokémon Company. CompoDex is an unofficial, fan-made project and is not affiliated with, sponsored by, or endorsed by any of them.

### Sprite and artwork attribution

Pokémon sprites and official artwork displayed in the demo are sourced from [PokéAPI](https://pokeapi.co) and the [PokeAPI/sprites](https://github.com/PokeAPI/sprites) repository. These assets are used solely for demonstration purposes and remain the property of their respective owners (Nintendo / Game Freak / The Pokémon Company).

### Built on open-source foundations

CompoDex is built on top of:

- [shadcn/ui](https://ui.shadcn.com) — MIT License
- [Radix UI](https://www.radix-ui.com) — MIT License

<div align="center">

**[Documentation](https://compodex.netlify.app/docs/introduction) · [Demo](https://compodex.netlify.app/pokedex)**

</div>
