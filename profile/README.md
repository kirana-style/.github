<h1 align="center">Kirana</h1>

<p align="center"><b>Write objects. Read classes. Ship CSS.</b><br>Light through every line of your styles.</p>

<p align="center"><a href="https://kirana.style">kirana.style</a> · <a href="https://kirana.style/docs">Docs</a> · <a href="https://play.kirana.style">Playground</a> · <a href="https://ui.kirana.style">Kirana UI</a> · <a href="https://kirana.style/blog">Blog</a></p>

CSS-in-JS with a Rust engine of its own. Start with plain style objects and grow into tokens and
themes; Kirana compiles them into one small, atomic stylesheet at native speed, turns mistakes into
compile errors, and shows every element's CSS on its line in your editor.

```tsx
import { css } from "@kirana-style/core"

const styles = {
  card: css({ display: "grid", gap: "1rem", padding: "1rem" }),
}

export const Card = () => <article sx={styles.card} /> // ▦ grid · gap 1rem · p 1rem
```

## Try it

```bash
npx kirana-style@latest init
```

`init` finds your framework and bundler, shows every change it would make, and writes them once you
agree. To try Kirana with nothing installed, open the [playground](https://play.kirana.style).

## The ecosystem

**The compiler.** A Rust engine on [oxc](https://oxc.rs), with a WASI build that writes the same
bytes where no native one runs. It reads typed style objects at build time and writes one layered,
atomic stylesheet: one rule per distinct declaration, shared by every element that uses it.
[Diagnostics](https://kirana.style/docs/tooling/diagnostics) with a code and a line catch what used to
fail silently, and the `kirana-style` command builds, checks, traces and migrates (`init`, `dev`,
`build`, `check`, `trace`, `analyze`, `doctor`, `export`, `migrate`, `ui`, `lsp`).

**Authoring.** `@kirana-style/core`: `css`, `recipe`, `relation`, `select`, `defineTokens`,
`defineTheme`, `keyframes` and more, all compiled away. Styles merge per property instead of
colliding, and a parent styles its children without overriding their own styles. Start with plain
objects; add tokens, themes, recipes and the ready-made scales of `@kirana-style/preset-scales` when
your design system grows.

**Kirana UI.** [Ready-made components](https://ui.kirana.style), blocks and charts in shadcn/ui's
design, rebuilt on Kirana for React, Vue, Svelte, Solid and Angular. `kirana-style ui add` copies them
into your project as source, and they are yours to change.

**Kirana Primitives.** [Headless components](https://ui.kirana.style/docs/primitives) for the same five
frameworks, and as custom elements where there is none: `@kirana-ui/react` and its siblings.

**Frameworks.** `sx` compiles in React, Preact, Solid, Qwik, Vue, Svelte, Astro, Angular and Ember.
There is a [guide](https://kirana.style/docs/frameworks/overview) for each, and for what is built on
them: Next.js, React Router, TanStack Start, Nuxt, SvelteKit and more. Server templates read the same
class map in Laravel, Symfony, Rails, Phoenix and AdonisJS.

**Bundlers.** Vite, Rolldown, webpack, Rspack, Rsbuild, Parcel, Bun and esbuild, plus PostCSS and Jest.

**Editors.** The language server writes each element's CSS at the end of its line, draws the box
model on hover and says which entry wins and why. VS Code, Cursor, Windsurf and Antigravity share one
extension, with a Style Inspector and Style Fold; Zed, Neovim and Helix get the same server.

**Linters.** Rules read from the compiler itself, for Oxlint and ESLint, and a set of them for Biome.

**Coding agents.** Agent skills, `llms.txt`, `llms-full.txt`, a markdown twin of every docs page,
diagnostics as JSON, and an MCP server for Kirana UI (`kirana-style ui mcp`).

## Where it is published

| Registry | Package |
| --- | --- |
| npm | `kirana-style`, the command line; `@kirana-style/*`, the compiler; `@kirana-ui/*`, Kirana Primitives |
| RubyGems | `kirana` |
| Hex | `kirana` |
| Packagist | `kirana-style/kirana` (also as `kirana/kirana`) |
| VS Code Marketplace · Open VSX | `kirana-style.kirana` |

## Repositories

- [`kirana`](https://github.com/kirana-style/kirana): the compiler, its packages, the editor
  extensions, the helpers for server templates and [kirana.style](https://kirana.style).
- [`kirana-ui`](https://github.com/kirana-style/kirana-ui): Kirana UI, its registry and
  [ui.kirana.style](https://ui.kirana.style).
- [`primitives`](https://github.com/kirana-style/primitives): Kirana Primitives.
- [`kirana-play`](https://github.com/kirana-style/kirana-play): the playground,
  [play.kirana.style](https://play.kirana.style).
- [`kirana-lab`](https://github.com/kirana-style/kirana-lab): public benchmarks and conformance
  checks, the same applications built with Kirana, StyleX and Tailwind CSS.
- [`kirana-php`](https://github.com/kirana-style/kirana-php) and
  [`kirana-php-alias`](https://github.com/kirana-style/kirana-php-alias): read-only mirrors of the PHP
  helper, for Packagist.

## Status

Kirana is on npm and before 1.0: a minor version may still change the API, and its release notes say
how to move. What each release brought is in the [changelog](https://kirana.style/changelog).

Contact: hello@kirana.style · Security: see the [security policy](https://github.com/kirana-style/.github/blob/main/SECURITY.md)
