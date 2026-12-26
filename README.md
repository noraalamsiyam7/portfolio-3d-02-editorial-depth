# Portfolio Serial 02 — The Daily Portfolio (Newspaper Issue)

Serial **02** of 10 portfolio demos. **This redesign replaces the previous
same-template version** ("Editorial Depth" canvas hero + generic cards) with
a completely different concept: the whole page is a newspaper issue.

## Concept
- **Demo person:** Nusrat Jahan — brand & editorial designer, Chattogram
  *(fictional, labelled DEMO on-page)*
- **Platform / vibe:** cream newsprint with subtle paper texture, black ink,
  burgundy accent; serif newspaper typography (Georgia/Times system stack),
  Arial for datelines/labels. Masthead "The Daily Portfolio" with ears,
  strap line, issue/date/price line ("Price: one WhatsApp message*"),
  double rules and a table of contents (A1 Front page … C2 Subscribe).
- **Modules:** front-page lead story with byline, drop cap and multi-column
  article (2 columns desktop, collapses to 1 on phone) · **animated 3D
  scene** (below) with photo-style caption · demo stats strip · projects as
  front-page "Top stories" with rules, bylines, CSS-art plates with captions
  and demo results · pull quote · services as a boxed **classifieds** section
  with demo prices · process as "How an issue is made" · FAQ as "Letters to
  the editor" · burgundy **subscription** (WhatsApp) box with dashed demo
  coupon · colophon footer · sticky mobile WhatsApp/top-stories bar.
- **Interaction:** live issue date in the dateline, scroll reveal, pointer
  parallax on the 3D scene, native `<details>` letters.

## 3D scene + performance
- Custom canvas 3D (no library, no external assets): **extruded serif
  letters "NJ"** built from stacked burgundy depth layers with a lit
  cream→gold→burgundy face, ink outline, moving gloss sweep and soft ground
  shadow, surrounded by four **folding paper pages** (projected quads with
  fold shading, printed headline bars/lines, burgundy initials) floating
  over faint newsprint columns with soft shadows on the paper.
- Renders at `devicePixelRatio` **capped at 2** for sharpness; resizes via
  `ResizeObserver`; **pauses when the tab is hidden**; fewer extrusion
  layers/particles/columns on small screens; pointer parallax (passive).
- `prefers-reduced-motion`: scene renders one static frame, reveals disabled.
  Graceful fallback: if canvas is unavailable the gradient plate + caption
  still read as intentional artwork.

## Phone rules (built in)
Viewport meta; no horizontal overflow/clipping at 360–390px (contents strip
scrolls internally, columns collapse, justified text hyphenates); 17px body;
48px+ tap targets; sticky mobile CTA; hero scene fills its plate on phone
and desktop; no external fonts/images — CSS/canvas artwork only.

## Replace-demo checklist
1. Real name, role, city, biography — remove every DEMO label only when true.
2. Real project stories with permitted results; replace CSS-art plates with
   real work images (optimised) or keep as labelled concept art.
3. Real services/prices in the classifieds, real process terms, real stats.
4. Real testimonial with permission, or delete the pull quote; delete or
   honour the demo coupon.
5. WhatsApp placeholder (`href="#subscribe"`, "add real number") → real
   `wa.me` link with prefilled message.
6. Domain, SEO title/description, OG image, analytics; QA buttons, slow 4G,
   360/390px + desktop, reduced-motion, share preview.

## Run / check
Open `index.html` in any browser. Check phone width first, then desktop.
JS verified with `node --check` on the extracted script.

## Signature wow moment (masterpiece pass)
Hover/tap/Enter the front-page headline: every letter scatters like loose type, then reassembles. "Flip this page" turns a printed page over the 3D plate (Page A2 reveal). Magnetic buttons + burgundy cursor glow on fine pointers; entrance <1s; reduced-motion disables scatter/flip animation.
