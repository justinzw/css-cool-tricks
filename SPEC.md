# CSS Cool Tricks - Interactive Learning

## Concept & Vision

An interactive playground that teaches developers cool CSS techniques through hands-on examples. Each section reveals a trick with live, editable code and a visual demonstration. The vibe is "CSS magic show" — surprising, delightful, and immediately useful.

## Design Language

**Aesthetic:** Dark developer canvas with neon accent glows, like a code editor meets synthwave

**Colors:**
- Background: #0d0d12
- Surface: #16161d
- Border: #2a2a35
- Text: #e4e4eb
- Muted: #6b6b7a
- Accent (cyan): #00f0ff
- Accent (magenta): #ff00aa
- Accent (yellow): #f0ff00
- Success: #00ff88

**Typography:**
- Headings: "Space Grotesk" (700) — geometric, techy
- Body: "IBM Plex Sans" (400, 500) — readable code-adjacent
- Code: "JetBrains Mono" (400) — premium monospace

**Motion:**
- Smooth reveals on scroll (400ms ease-out)
- Interactive elements have subtle glow pulse on hover
- Code editor has instant feedback, no lag

**Icons:** Phosphor Icons (thin weight)

## Layout & Structure

Single-page scrolling experience with alternating rhythm:
1. Hero — Title + animated CSS trick teaser
2. Trick cards — Each trick in a self-contained card with:
   - Title + description
   - Live demo area (visual)
   - Code editor (editable, with copy button)
   - "How it works" expandable explanation

Grid of 8 tricks covering:
1. Glassmorphism (backdrop-filter blur)
2. Gradient text
3. Animated borders
4. Morphing shapes (clip-path)
5. Floating labels
6. Scroll-driven animations
7. Custom scrollbar
8. Sticky stacks (position: sticky)

## Features & Interactions

- **Live code editing:** contenteditable code blocks that update demos in real-time
- **Copy code:** One-click copy with visual feedback
- **Expand explanations:** Accordion-style "How it works" sections
- **Smooth scroll:** Navigation dots for each trick, smooth scroll to section
- **Dark theme toggle:** (optional, default dark)

## Component Inventory

### Navigation Dots
- Fixed right side, vertical dots representing each trick
- Active dot glows cyan
- Hover shows trick name tooltip

### Trick Card
- States: default (visible), hover (border glow intensifies)
- Contains: header, demo, code editor, explanation toggle

### Code Block
- Monospace, syntax-highlighted appearance (CSS only, no JS lib)
- Editable contenteditable
- Copy button top-right, shows "Copied!" for 2s

### Demo Area
- Renders the CSS trick live
- Contained in a bordered preview box

### Explanation Accordion
- Collapsed by default
- "How it works" header is clickable
- Expands with smooth height animation

## Technical Approach

- Single HTML file with embedded CSS and minimal vanilla JS
- No frameworks, no build step
- CSS custom properties for theming
- Intersection Observer for scroll-triggered animations
- contenteditable for live code editing