# Design Guidelines: Video Highlight Creator

## Design Approach

**Reference-Based Approach** - Drawing inspiration from modern video editing tools (CapCut, Veed.io, Runway) with emphasis on speed, clarity, and minimal friction. The interface prioritizes efficient workflows with a sophisticated dark theme that reduces eye strain during extended editing sessions.

## Core Design Elements

### A. Color Palette

**Dark Mode (Primary):**
- Background Base: `222 15% 8%` - Deep charcoal for main canvas
- Surface: `222 15% 12%` - Elevated panels and cards
- Surface Elevated: `222 15% 16%` - Modals, dropdowns, active states
- Border: `222 15% 22%` - Subtle separators

**Accent Colors:**
- Primary: `210 100% 58%` - Vibrant blue for CTAs, active states
- Primary Hover: `210 100% 52%` 
- Success/Progress: `158 64% 52%` - Green for completion states
- Muted Text: `222 10% 65%` - Secondary text

**Functional Colors:**
- Timeline Ruler: `222 15% 28%` - Video timeline markers
- Waveform: `210 100% 58%` with 40% opacity
- Selected Clip: `210 100% 58%` with 15% opacity background

### B. Typography

**Font Stack:**
- Primary: 'Inter' from Google Fonts - Clean, highly legible at all sizes
- Monospace: 'JetBrains Mono' - For timecodes and technical displays

**Hierarchy:**
- Hero Headline: 3.5rem (desktop) / 2.25rem (mobile), font-weight 700
- Section Headers: 2rem, font-weight 600
- Body: 0.938rem, font-weight 400
- Caption/Metadata: 0.813rem, font-weight 500
- Timecodes: 0.75rem monospace

### C. Layout System

**Spacing Primitives:** Use Tailwind units of `2, 4, 6, 8, 12, 16` for consistent rhythm
- Component padding: `p-4` to `p-6`
- Section spacing: `py-12` (mobile) to `py-20` (desktop)
- Element gaps: `gap-4` for tight groupings, `gap-8` for separated sections

**Container Strategy:**
- Landing page: `max-w-7xl` centered
- Editor workspace: `w-full` with sidebars at `w-64` (collapsible on mobile)
- Form elements: `max-w-2xl`

### D. Component Library

**Navigation:**
- Floating header with backdrop blur (`backdrop-blur-md bg-[#1a1a1a]/80`)
- Logo left, minimal nav links center, "Upload Video" primary CTA right
- Mobile: Hamburger menu, slide-in drawer

**Landing Page:**
- Hero: Full-width video demo (muted autoplay) with centered overlay content
- Headline + subheadline with prominent "Try Now" CTA (`bg-[hsl(210,100%,58%)]`)
- 3-column feature grid showcasing: AI Detection, Timeline Editor, One-Click Export
- Social proof section: Integration logos in grayscale, color on hover
- Pricing/FAQ accordion (if needed)

**Upload Interface:**
- Drag-and-drop zone with dashed border (`border-2 border-dashed border-[hsl(222,15%,22%)]`)
- Two-tab system: "Upload File" | "Paste URL"
- Large cloud upload icon with animated pulse on hover
- Progress bar: Linear gradient `from-[hsl(210,100%,58%)] to-[hsl(158,64%,52%)]`
- Processing animation: Spinning dots or skeleton waveforms

**Editor Page:**
- **Layout:** Top preview player (16:9), bottom timeline (30% viewport height)
- **Timeline:** Horizontal scrollable canvas with zoom controls (`-/+` or pinch)
- **Clip Cards:** Blue highlight borders when selected, drag handles on edges
- **Sidebar:** Suggested highlights list (scrollable cards), manual trim controls
- **Preview Controls:** Play/pause, frame-by-frame navigation, volume slider
- **Export Panel:** Fixed bottom bar with duration display, format selector, "Export" CTA

**Export/Share Page:**
- Success state with checkmark animation
- Download button (primary) + social platform icons (outline style)
- Preview of generated video in card with platform-specific aspect ratios

**Buttons:**
- Primary: `bg-[hsl(210,100%,58%)] hover:bg-[hsl(210,100%,52%)] px-6 py-3 rounded-lg`
- Secondary: `border border-[hsl(222,15%,22%)] hover:bg-[hsl(222,15%,16%)]`
- On-image buttons: `backdrop-blur-md bg-white/10 border border-white/20`

**Forms:**
- Input fields: `bg-[hsl(222,15%,12%)] border border-[hsl(222,15%,22%)] focus:border-[hsl(210,100%,58%)]`
- Labels: `text-[hsl(222,10%,65%)] text-sm mb-2`

### E. Animations

**Minimal Motion:**
- Button hover: Subtle lift (`translate-y-[-2px]`) + shadow increase
- Timeline scrubbing: Smooth `scroll-behavior: smooth`
- Modal entry: Fade + scale from 95% to 100%
- Progress indicators: Linear indeterminate shimmer
- No flashy page transitions - instant navigation with content crossfade

## Images

**Hero Section Image:**
- Full-width video demonstration (actual screen recording or high-quality mockup)
- Shows the editor interface in action with timeline visible
- Overlay: Semi-transparent gradient from bottom (`bg-gradient-to-t from-[hsl(222,15%,8%)] to-transparent`)
- Alternative: Abstract video editing metaphor (film strips, waveforms) if demo video unavailable

**Feature Section Icons:**
- Use Heroicons (outline style) for consistency
- Size: `w-10 h-10` in blue accent color
- Icons: Sparkles (AI), Film (Editor), Share (Export)

**Platform Integration Logos:**
- TikTok, Instagram, YouTube logos in grayscale filter
- Hover: Full color with slight scale (`scale-105`)

## Responsive Behavior

**Breakpoints:**
- Mobile: Stack all columns, collapsible timeline to overlay
- Tablet (md): 2-column feature grid, side-by-side upload options
- Desktop (lg): Full 3-column layout, persistent sidebar

**Mobile Editor:**
- Preview takes 60% viewport, timeline overlay from bottom
- Swipe up to expand timeline to full screen
- Suggested highlights in bottom sheet drawer