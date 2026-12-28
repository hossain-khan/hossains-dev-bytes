# Changelog

Below is a summary of all changes and visual improvements implemented in the blog

### Recent Modifications

- **Dec 27, 2026** - `<pending>`: feat(about): introduce the blog and recommend four posts for new readers
  > *Added a personal introduction, refreshed the project cards and tool labels, and linked the existing LinkedIn and Bluesky profiles from the About page.*

- **Dec 14, 2026** - `<pending>`: chore(deps): update dependencies to latest minor/patch and GitHub Actions to latest major versions
  > *Updated Astro to v7.5.1, `@astrojs/cloudflare` to v14.4.11, `@astrojs/mdx` to v8.2.0, `@astrojs/markdown-remark` to v7.4.0, Wrangler to v4.173.1, ESLint to v10.17.0, Prettier to v3.10.3, Vitest to v5.1.2, and companion packages to their latest minor/patch releases, removed the obsolete `@emnapi/runtime` pnpm override for `@astrojs/astro2tsx@0.1.6`, upgraded GitHub Actions workflows to `actions/checkout@v7` and `actions/setup-node@v7`, and disabled the Junie workflows (`.github/workflows/junie*.yml.disabled`).*

- **Nov 06, 2026** - `<pending>`: feat(ui): generalize card glow cursor tracking across all pages with leak prevention
  > *Extracted and generalized card glow cursor tracking into `src/scripts/cardGlow.ts` with `requestAnimationFrame` frame batching and `AbortController` cleanup on `astro:page-load`, enabling smooth cursor-following radial highlights across `/posts`, `/tags`, `/archives`, and `/galleries` with touch device and reduced-motion guards.*

- **Nov 06, 2026** - `<pending>`: feat(typography): enhance line wrapping with text-wrap balance and pretty
  > *Configured `text-wrap: balance` for all headings (`h1`–`h6`) in base styles and article prose to distribute multi-line titles symmetrically, and applied `text-wrap: pretty` to paragraphs, blockquotes, and list items to eliminate single-word orphans.*

- **Nov 06, 2026** - `<pending>`: chore(deps): update all dependencies to latest patch and minor versions
  > *Updated Astro to v7.4.7, `@astrojs/cloudflare` to v14.4.6, `@astrojs/mdx` to v8.1.3, Tailwind CSS to v4.3.5, Wrangler to v4.158.0, Vitest to v5.1.0, Satori to v0.63.2, Pagefind to v1.6.0, ESLint to v10.14.0, and added a pnpm override pinning `@emnapi/runtime` to 1.11.3 to avoid breaking beta changes in `@astrojs/check`.*

- **Oct 31, 2026** - `<pending>`: chore(tooling): ignore worker-configuration.d.ts in ESLint and fix Prettier Astro parser errors
  > *Added `worker-configuration.d.ts` to ESLint ignores, fixed JSX comment and conditional `<script>` syntax in `DataTable.astro`, `index.astro`, and `Layout.astro` so Prettier succeeds across the entire codebase, formatted all files, and re-enabled `pnpm run format:check` in CI.*

- **Oct 31, 2026** - `3b57bb2`: feat(a11y): migrate SearchModal to native <dialog> element with focus trapping
  > *Converted `SearchModal.astro` from a custom `<div role="dialog">` to a native `<dialog closedby="any">` opened via `showModal()`, providing top-layer rendering, automatic keyboard focus containment, native `Escape` and light-dismiss handling, and CSS `overscroll-behavior: contain` on `:modal` and `::backdrop`.*

- **Oct 31, 2026** - `d344ed5`: fix(styles): add color-scheme to theme selectors and define --muted-foreground token
  > *Added `color-scheme: light` and `color-scheme: dark` on the root theme selectors in `global.css` for native browser UI theming, and defined `--muted-foreground` (`#64748b` light / `#94a3b8` dark) plus its `@theme inline` Tailwind token used by `Header.astro`, `Footer.astro`, and `posts/[...page].astro`.*

- **Oct 31, 2026** - `acd297d`: fix(perf): prevent scroll and astro:after-swap event listener leaks in PostDetails.astro
  > *Converted the inline rerun script in `PostDetails.astro` to a module script managed by `AbortController` on `astro:page-load`, added CSS `animation-timeline: scroll()` with a JS scroll fallback, and reset/cleaned up the reading progress bar across View Transitions.*

- **Oct 31, 2026** - `aeecd6f`: feat(about): overhaul About page with brief bio and visual bento grid
  > *Replaced generic bullet lists on the About page with a concise 2-sentence bio and an interactive Bento Grid showcasing Featured Builds (CodeMateX, Compose Highlight, TRMNL, Snippet), Stack & AI Toolkit, Beyond the Terminal fun facts, and a quick-connect bar.*

- **Oct 18, 2026** - `<pending>`: chore: update all dependencies to latest stable
  > *Updated Astro to v7.4.0, `@astrojs/cloudflare`, `@astrojs/mdx`, Satori to v0.62.0, Vitest to v5, ESLint, Wrangler, `@mastrojs/markdown` to v0.2.2 and other packages. TypeScript stays on 6.x because `astro check` and typescript-eslint don't support TypeScript 7 yet. Tightened frontmatter typing in `publishToAtmosphere.ts` for the new `@mastrojs/markdown` types.*

- **Oct 18, 2026** - `<pending>`: ci: integrate JetBrains Junie GitHub Action for automated reviews and agent tasks
  > *Added JetBrains Junie GitHub workflows (`junie.yml` and `junie-code-review.yml`) with OpenRouter BYOK authentication, linked project guidelines via `.junie/guidelines.md`, and documented configuration in `docs/JUNIE_AUTOMATION.md`.*

- **Sep 08, 2026** - `<pending>`: feat(og): update post OG background with refined artwork and safe area coordinates
  > *Replaced `open-graph-base-background.png` with refined 1678x937 artwork featuring an updated red ladybug and rounded Android emblem. Recalculated and updated monitor and sticky note safe drawing coordinates for the 1200x630 OG canvas.*

- **Sep 03, 2026** - `<pending>`: fix(ui): preserve space between year and site title in footer copyright
  > *Added explicit inline whitespace `{" "}` between `{currentYear}` and `{SITE.title}` in the footer component to avoid Astro compiler whitespace collapsing.*

- **Sep 03, 2026** - `ea98725`: chore: upgrade production dependencies and companion tooling
  > *Upgraded Astro to v7.3.1, `@astrojs/mdx` to v8.0.0, `@astrojs/cloudflare` to v14.3.0, Tailwind CSS to v4.3.3, and updated companion build tools including Wrangler and ESLint.*

- **Jul 04, 2026** - `<pending>`: ci: upgrade workflow actions to resolve Node.js deprecation warnings
  > *Updated GitHub Actions workflow configuration by upgrading `pnpm/action-setup` to `@v6` to run natively on the Node 24 runtime and resolve Node.js 20 deprecation warnings.*

- **Jun 12, 2026** - `35e4312`: fix: normalize logo SVG text alignment across browsers
  > *Replaced the `bytes` portion of the logo from a `tspan` using `baseline-shift` to a plain SVG text node with explicit coordinates. This avoids Firefox's inconsistent SVG baseline handling and keeps the header logo aligned the same way as Chrome during normal and hover states.*

- **Jun 06, 2026** - `<pending>`: feat: add Standard.site support for Bluesky "View publication" button
  > *Integrated `@mastrojs/atproto` to sync blog posts to the ATmosphere (ATproto network). Each post page now includes a `<link rel="site.standard.document">` tag, and a build-time script creates/updates Standard.site records on Bluesky. When links are shared on Bluesky, readers see a "View publication" button with rich metadata. rkeys are derived from URL paths so no frontmatter changes are needed.*

- **Apr 26, 2026** - `44cf8b1`: feat: add remark-github-alerts support with styled callouts
  > *Installed `remark-github-alerts` and wired it into `astro.config.ts` so all `.md` and `.mdx` posts support GitHub-style alert syntax (`> [!NOTE]`, `> [!TIP]`, `> [!WARNING]`, `> [!IMPORTANT]`, `> [!CAUTION]`). Added themed CSS in `global.css` using site CSS variables with full dark/light mode support.*

- **Apr 24, 2026** - `0df71d8`: chore: replace default OG image with custom hossain-dev-bytes branding
  > *Swapped out the generic fallback OG image with a custom-branded hossain-dev-bytes image so social previews for posts without a dedicated image use the site's own identity.*

- **Apr 13, 2026** - `80b0480`: feat: add TL;DR AI Summary button in post header
  > *Added a "TL;DR" chip button beside the author/date row in each post header. Clicking it triggers the AI summarization flow directly, giving readers a quick shortcut to get the post's key points without scrolling to the AI assistant panel.*

- **Apr 12, 2026** - `b7b987e`: feat: add GooglePlayEmbed component for Google Play app cards
  > *New `GooglePlayEmbed` component that fetches live app metadata (icon, rating, install count) from Google Play at build time and renders a styled card. The app icon is inlined as base64 to avoid hotlinking. Includes a dark-mode-aware design and a fallback link if the fetch fails.*

- **Apr 12, 2026** - `753361b`: chore: remove Google Analytics tag
  > *Removed the Google Analytics (`gtag.js`) script from the site layout entirely. No replacement added at this time.*

- **Apr 12, 2026** - `37f0630`: feat: add post tags to OG image sticky note area
  > *Post tags are now rendered inside the sticky note area of the OG image with dynamic font sizing so they fit without overflow. Tags are sorted and truncated when there are too many.*

- **Apr 12, 2026** - `bcb6705`: feat: custom OG image with pixel-art background and Jersey 10 font
  > *Replaced the default OG image with a dynamically generated image per post. Uses a pixel-art style background pattern, the Jersey 10 display font for the post title, and a sticky-note area for author and tags. Generated at build time via Astro's `@astrojs/og` integration.*

- **Apr 24, 2026** - `a713651`: chore: replace Sriracha with Lora (Google Font) for blockquotes
  > *Swapped the blockquote font from Sriracha (Thai handwriting) to Lora (Google Fonts serif). Lora is a warm editorial serif that pairs well with a tech blog. Registered via `fontProviders.google()` in `astro.config.ts`, self-hosted by Astro at build time.*

- **Apr 24, 2026** - `09ca7c0`: feat: rotating loading messages with shimmer effect while AI responds
  > *Replaced the static "Thinking…" label with 10 fun rotating messages (e.g. "Consulting the AI oracle…", "Summoning knowledge…") that cycle every 2.5 seconds. Added a CSS shimmer (opacity pulse) animation on the loading text.*

- **Apr 24, 2026** - `6fa34ce`: fix: keep loading indicator until first content token arrives in SSE stream
  > *With Gemma 4's OpenAI-compatible streaming, the first SSE chunks carry only metadata (role, finish_reason) with no content. The old code hid the loading indicator on reader creation, causing a blank gap. Now the indicator stays visible until the first real content token arrives.*

- **Apr 24, 2026** - `cca8bd0`: docs: explain SSE streaming architecture and model-specific response formats
  > *Added inline code comments documenting the full SSE flow (client → Worker → Workers AI), the OpenAI-compatible delta format used by Gemma 4, the older Workers AI native format used by LLaMA 3, and links to official Cloudflare and OpenAI reference docs.*

- **Apr 24, 2026** - `bca1d25`: fix: support OpenAI streaming delta format for Gemma 4 SSE chunks
  > *Gemma 4 uses the OpenAI-compatible streaming schema: `choices[0].delta.content`. The SSE parser now checks all three known shapes in priority order: OpenAI delta → Workers AI `response` → `text` fallback, making the component model-agnostic.*

- **Apr 24, 2026**: chore: switch AI model to `@cf/google/gemma-4-26b-a4b-it` and increase context window
  > *Replaced LLaMA 3.1 8B with Google Gemma 4 26B (256K token context window). Increased `MAX_CONTENT_LENGTH` from 8,000 to 20,000 chars to send full post content without truncation. Model is still configurable via `AI_MODEL` in `wrangler.jsonc`.*

- **Apr 11, 2026** - `2a65811`: feat: route AI calls through AI Gateway for rate limiting and observability
  > *Added Cloudflare AI Gateway as an intermediary for all Workers AI requests. The gateway (`hossains-dev-bytes`) provides native rate limiting (configurable in the Cloudflare dashboard), response caching, and a usage analytics dashboard — with no custom quota tracking code needed. The `AI_GATEWAY_ID` var in `wrangler.jsonc` controls which gateway is used. The API endpoint detects 429 responses from the gateway and returns a user-friendly "Daily AI usage limit reached" message.*

- **Apr 11, 2026** - `f48cd39`: fix: call marked.parseInline() in all inline renderers so bold/italic/code actually render
  > *Root cause: in marked v18, all renderer callbacks receive raw markdown as `text` — not pre-rendered HTML. `**bold**` inside paragraphs, headings, and `strong` wrappers was never processed. Fixed by calling `marked.parseInline(text)` in `strong`, `em`, `paragraph`, and `heading` renderers.*

- **Apr 11, 2026** - `60bef2a`: fix: render inline markdown (bold, code) inside list items using marked.parseInline
  > *List item `text` is raw markdown source. Replaced `item.text` with `marked.parseInline(item.text)` in the custom `list` renderer so bold, italic, and inline code inside list items are properly rendered.*

- **Apr 11, 2026** - `7570c5f`: feat: use marked + DOMPurify for full markdown rendering in AI response
  > *Replaced the hand-rolled regex markdown parser in the AI assistant with [marked](https://marked.js.org/) v18 + [DOMPurify](https://github.com/cure53/DOMPurify) v3. All markdown tokens (bold, italic, lists, headings, code blocks, inline code) are rendered with Tailwind-styled custom renderers. DOMPurify sanitizes all AI-generated HTML before it is inserted into the DOM.*

- **Apr 6, 2026** - `42a90a2`: feat: inline code rendering in AI responses (`backtick` → `<code>`)
  > *Extended the AI response renderer to handle single-backtick inline code spans, wrapping them in styled `<code>` elements.*

- **Apr 6, 2026**: feat: code block rendering in AI responses (triple backtick → `<pre><code>`)
  > *AI responses containing fenced code blocks are now rendered as properly styled `<pre><code>` blocks with an optional language badge.*

- **Apr 6, 2026**: feat: switch AI model to `@cf/meta/llama-3.1-8b-instruct-fp8`
  > *Replaced the default Gemma model with LLaMA 3.1 8B (fp8 quantized) after encountering inference failures with the previous model. Model is now configurable via `AI_MODEL` env var in `wrangler.jsonc` — no code change required to swap models.*

- **Apr 5, 2026**: feat: AI Post Assistant — per-post summarization and Q&A chat
  > *Added `AiPostAssistant.astro` component, rendered on every blog post page via `PostDetails.astro`. Provides a "Summarize" button and a follow-up Q&A chat panel powered by Cloudflare Workers AI. Responses stream via Server-Sent Events. The full post content (up to 8,000 chars) is sent as a system prompt so answers are grounded in the article.*

- **Feb 25, 2026** - `0dd2760`: style: Remove macOS window header from code blocks and simplify their styling
  > *Simplified the appearance of code blocks, removing macOS-style buttons and temporary borders that presented visual glitches.*
- **Feb 25, 2026** - `cd76708`: feat(ui): premium tech redesign for post layouts and secondary navigation
  > *Immersive redesign of individual article layouts (Hero card, transitions, and separators), along with a complete overhaul of the Breadcrumb component and Back Button (terminal pill style).*
- **Feb 24, 2026** - `6b81421`: refactor(ui): extract pagefind premium styles to global.css and unify SearchModal and search page designs
  > *Unified search aesthetics across the site, centralizing global styles and integrating blur effects into the Search Modal.*
- **Feb 24, 2026** - `429c382`: feat(ui): premium redesign of posts page with integrated pagefind search, 3-column grid layout, glassmorphism pagination buttons, and empty state component
  > *Deep transformation of the `/posts` page: 3-column grid for articles, integrated modern search, "Apple-style" pagination, and a polished empty state (404) component.*
- **Feb 24, 2026** - `5bc0f29`: UI/UX: Overhaul Footer component
  > *Modernized the Footer incorporating Glassmorphism and interactive physics on social buttons.*
- **Feb 24, 2026** - `4abb910`: UI/UX: Overhaul mobile menu & refine hover interactions
  > *Refined mobile navigation menu with fluid animations and polished hover states.*
- **Feb 24, 2026** - `eef3d5b`: UI/UX: Implement Scroll Physics & Premium Desktop Nav (Phase 1 & 2)
  > *Redesigned the desktop Header with dynamic behaviors based on continuous scroll, giving the site native-app-like physics.*
- **Feb 24, 2026** - `7c2a34a`: UI/UX: Design and semantic improvements on the Homepage
  > *Improved Homepage readability, enhancing stellar call-to-action buttons (Aurora effect) and enabling text selection within clickable cards.*

### Project Initiation
- **Feb 22, 2026** - `7382c85`: init: initial commit
