# Nocturne

A dark-only theme family for [Zed](https://zed.dev) — 13 variants across pure-black and slightly-lifted-dark bases, each giving distinct colors for code, **brackets**, and **function names**.

### Restrained (calm palettes — function ≠ bracket ≠ variable, no rainbow)

| Variant | Background | Function | Bracket | Variable |
| ------- | ---------- | -------- | ------- | -------- |
| **Carbon** | `#000000` | calm blue `#6cb6ff` | amber `#d7a45c` | cool gray `#cfd3da` |
| **Graphite** | `#16181c` | gold `#e3b341` | cyan `#6fb8c9` | warm gray `#cbcfd6` |
| **Fjord** | `#000000` | muted teal `#5cb6a8` | clay `#d39a7a` | cool gray `#cdd2d8` |

In these three, variables sit close to the foreground so they recede, the function color is the one clear accent, brackets are a distinct muted hue, and delimiters/operators stay dim gray — so brackets are the only colored punctuation.

### Foundation

| Variant | Background | Feel | Functions | Keywords | Brackets |
| ------- | ---------- | ---- | --------- | -------- | -------- |
| **Absolute** | `#000000` | Pure black, neon, high contrast | cyan `#5af2ff` | pink `#ff6ac1` | orange `#ff9e64` |
| **Matte** | `#1c1c1e` | Soft matte pastels | periwinkle `#82aaff` | mauve `#c792ea` | amber `#e0af68` |
| **Dusk** | `#282c34` | Lighter warm dark | blue `#61afef` | rose `#e06c9f` | teal `#56b6c2` |

### Expressive (more color, livelier)

| Variant | Background | Character |
| ------- | ---------- | --------- |
| **Aurora** | `#000000` | aurora teal/mint + violet |
| **Ember** | `#000000` | warm fire: coral, amber, gold |
| **Synthwave** | `#000000` | retro neon magenta/cyan/peach |
| **Ocean** | `#000000` | cool blues, aqua, seafoam |
| **Spectrum** | `#000000` | maximum token differentiation |
| **Slate** | `#111316` | cool charcoal, balanced blues |
| **Mocha** | `#14110e` | warm near-black, soft pastels |

Every variant ships full UI theming (editor, tabs, panels, terminal ANSI, git status colors) plus an 8-color player palette for multibuffer cursors and collaboration.

## Install as a dev extension

1. Open Zed.
2. `cmd-shift-p` → **zed: install dev extension**.
3. Select this folder (`zed-nocturne-theme`).
4. `cmd-k cmd-t` (**theme selector**) → pick any **Nocturne** variant.

Zed hot-reloads edits to `themes/nocturne.json` while the dev extension is installed, so tweaking colors is instant.

## Publishing

To list it on the Zed registry, open a PR against [`zed-industries/extensions`](https://github.com/zed-industries/extensions) adding this repo as a submodule and an entry in `extensions.toml`.

## Structure

```
zed-nocturne-theme/
├── extension.toml          metadata
├── themes/
│   └── nocturne.json       the three-variant theme family
└── README.md
```
