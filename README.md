# web.tinta

Showcase site for Tinta, the PLUNZ colour palette, live at [tinta.plu.nz](https://tinta.plu.nz).

- **Dark:** Catppuccin-derived accents; backgrounds `#0F0F0F` and `#1C1C1C`; text, overlays and surfaces are neutral grays (blue tint removed).
- **Red text:** `red_text`, the red for text, icons and borders. It is `#F38BA8` (the red accent) in dark mode and `#D20F39` (Catppuccin Latte red, about 5.4:1 on white) in light mode, where the pastel red fails WCAG AA as text. Red fills keep `red`.
- **Status text:** `yellow_text`, `green_text` and `blue_text`, for status text, icons and state fills such as warnings, success, toggles and progress. In dark mode they equal the accents; in light mode they are `#7A5200`, `#17692A` and `#1B55B5` (about 6.5:1 on `#F7F7F9`), because the pastels and Catppuccin Latte yellow and green fail WCAG AA there.
- **Light:** the same accents; backgrounds `#F7F7F9` and `#FFFFFF`; neutral grays for text, overlays and surfaces.
- **Source of truth:** `src/palette.js` is the PLUNZ theme source for all products (`lib.storybook` tokens mirror it). The orange accent was Catppuccin's Peach.
- **Stack:** SolidJS, Vite, pnpm; static assets served by Cloudflare Workers.
- **Languages:** English, Portuguese, Spanish (device default, `plunz_locale` cookie). Group titles are translated in `src/palette.js`.

Commands: `pnpm install`, `pnpm dev`, `pnpm build` (also validates the CSS colours against the palette), `pnpm deploy`.

- **GTK theme:** [`themes/gtk`](themes/gtk/README.md) ships Tinta as a GTK 2/3/4 theme for the desktop.

See [AGENTS.md](AGENTS.md), the [src index](src/README.md), and the [workflow index](.github/workflows/README.md).
