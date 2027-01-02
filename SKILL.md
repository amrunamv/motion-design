---
name: motion-design
description: >-
  Unified global UI motion, micro-interaction, and scroll choreography skill for
  Flutter, React Native, and Web. Combines context-aware motion primitives
  (Shared Element, Spring, Morph, Stagger, Layout Animation, Rolling Numbers,
  Asymmetric Exit, Week Strip, Focus Banner, Animated Strikethrough, Reduced
  Motion), web scroll choreography (Parallax, Pinned Section, Horizontal
  Scroll), splash screen choreographies, timing scales, vector-first
  (CustomPainter/SVG/Rive) brand standards, character mascots & empty-state
  illustrations, stylized icon shells, integrated reference engines
  (Motion, Flutter Animate, React Native Reanimated, Rive), and UI/UX
  pre-flight pairing with `ui-ux-pro-max`. Strictly anti-slop (no cartoonish
  latency, 60-120fps).
---

# Unified Motion Design & UI Choreography

Replace vague `"animate it"` or `"make it cool"` motion with named, purposeful primitives tailored to the **platform**, **screen role**, and **user intent**. Never force every effect onto every screen.

---

## 1. Detect Context Before Choosing Motion

Inspect the project (`pubspec.yaml`, `package.json`, `composer.json`) and classify the target surface:

| Surface Mode | Examples | Apply | Avoid (Anti-Slop) |
| :--- | :--- | :--- | :--- |
| **Mobile App / Transactional UI** | Flutter apps, video feeds, auth, wallets, checkout, booking, activity | `Shared Element`, `Spring` (subtle), `Morph`, `Stagger` (initial load only), `Layout Animation`, `Rolling Numbers`, `Week Strip`, `Focus Banner`, `Checklist Strikethrough`, `Exit 250/150ms`, `Reduced Motion` | `Parallax` on forms/players, `Pinned` / `Horizontal` scroll hijacking, long staggers blocking quick taps |
| **Dashboard / Admin CMS** | Filament, React/Vue admin panels, POS, analytics | `Morph` (save/action buttons), `Layout Animation` (filters/rows), `Rolling Numbers` (KPIs), `Exit 250/150ms` (modals/drawers), `Reduced Motion` | `Parallax`, `Pinned` sections, `Horizontal` scroll hijacking, bouncy `Spring` on data tables |
| **Web Marketing / Landing Page** | Next.js/Astro/HTML product showcases | `Parallax` (`0.3×`/`1.0×`), `Pinned Section`, `Horizontal Scroll` (desktop `>=768px`), `Stagger`, `Rolling Numbers` (stats), `Spring` (CTAs), `Reduced Motion` | Scroll hijacking on `<768px` mobile touch viewports, animating layout properties (`top`/`left`/`width`/`height`) |

---

## 2. Match "Where" -> "What" (Decision Matrix)

- **Card / Thumbnail -> Detail Page:** `Shared Element` (`Hero` / View Transitions / `layoutId`, 1:1 anchor tag).
- **Button Press / Card Tap / Toggle:** `Spring` (damping ~0.75–0.85, ~115–150ms, subtle scale `0.97`, no cartoonish bounce).
- **Async Action Button (`Submit` -> `Loading` -> `Done`):** `Morph` (`AnimatedSwitcher` + fixed height/center so siblings don't jump).
- **List / Grid Initial Reveal:** `Stagger` (`40ms` per item, capped at `<= 8` items / `320ms`; skip on live search/filter updates).
- **Expandable Panel / Validation Error / Filter Change:** `Layout Animation` (`AnimatedSize` / FLIP so neighbors glide smoothly).
- **Wallet Balance / Coin Count / Price / Metric:** `Rolling Numbers` paired with `tabularFigures()` / `tabular-nums`.
- **Bottom Sheet / Modal / Drawer:** `Exit Animation` (**enter `250ms`**, **exit `150ms`**).
- **Week Strip / Day Filter (`MON`–`SUN`):** `Morph` + `Spring` (`AnimatedContainer` calendar-tab active pill, `220ms`, `Curves.easeOutCubic`, `Expanded` cells for `320px` overflow immunity).
- **Active Focus / Live Order Banner:** `Morph` + `Rolling Numbers` (`AnimatedSwitcher` `220ms` + live pulsing dot disabled on `Reduced Motion` + tabular `X of Y` counter).
- **Task / Order Checklist Item:** `Morph` + `Layout Animation` (`150–160ms` check circle scale/color morph + `200ms` left-to-right `AnimatedFractionallySizedBox` strikethrough + `180ms` opacity dim).
- **Hero Depth on Landing Page:** `Parallax` (`0.3×` background vs `1.0×` foreground, GPU `transform` only).
- **Multi-Stage Product Story on Landing Page:** `Pinned Section` (`pin: true`, discrete steps, desktop-first with clean mobile height).
- **Feature Cards / Timeline Track on Landing Page:** `Horizontal Scroll` (desktop scroll-linked `translateX`; native vertical stack or touch snap on `<768px`).
- **Every Screen (Mandatory Guard):** `Reduced Motion` (`MediaQuery.disableAnimationsOf(context)` / `prefers-reduced-motion: reduce` -> quick fade `0–150ms`, unpin scroll tracks, stop repeating pulses).

---

## 3. Core Principles, Spring Physics & Timing Scale

### A. Industry Pillars (Mobile & Web)
1. **Material Design 3 Expressive (Spatial vs. Effects Springs):**
   - **Spatial Springs** (position, size, scale, rotation): Allow subtle physical settle/overshoot. Presets: Fast (`damping ~0.6, stiffness ~800`), Default (`damping ~0.8, stiffness ~380`), Slow (`damping ~0.8, stiffness ~200`).
   - **Effects Springs** (opacity, color, text): **Critically damped (`damping = 1.0`) — never overshoot/rubber-band.** Presets: Fast (`3800`), Default (`1600`), Slow (`800`).
   - **Schemes:** Use `expressive` for consumer/delight surfaces; `standard` (tighter damping) for dense productivity/POS/admin tables.
2. **Apple Fluid Interfaces (Mobile Gesture Physics):**
   - **Responsive, Interruptible, Redirectable:** Touch reacts with 0ms delay; users can grab, halt, or reverse an animation mid-flight without waiting for queues to finish.
   - **Velocity Handoff:** Match release velocity on swipe/drag-to-dismiss (`gestureVelocity / totalDistance`) instead of starting from zero speed.
3. **Web Design Engineering Craft (Emil Kowalski / Rauno Freiberg):**
   - **Origin-Aware & Natural Scale:** Set `transform-origin` to the trigger element; never animate from `scale(0)`—start from `scale(0.93)`–`scale(0.95)`.
   - **`ease-out` for Entrances:** Never use `ease-in` for elements entering the viewport (feels sluggish).
   - **Skip Motion on High-Frequency Routine Actions:** Repetitive clicks/context menus should feel instant; sometimes animate *out* cleanly without heavy entrance delay.
   - **Smart Tooltip Group Delay:** First hovered tooltip waits briefly (~300–400ms) to avoid accidental triggers; subsequent tooltips hovered in the same group open **instantly (0ms)** without re-animating.
   - **`clip-path` Reveals & Tab Blends:** Prefer `clip-path: inset(...)` for crisp tab-indicator color blends or wipe reveals without layout shift.
   - **Zero Layout Shift & Safe Layers:** Never change `font-weight` on hover/selected states; animate GPU composite properties only (`transform`, `opacity`, `clip-path`); set `pointer-events: none` on decorative glows; suppress transient transitions during theme switching.

### B. The Timing Scale
- **100–150 ms (or `< 200 ms` Web micro-craft):** Micro-feedback (button press, checklist, toggle, hover). Curve: `Curves.easeOut` / `Curves.easeOutCubic`.
- **200–300 ms:** Standard UI transitions (dropdowns, tooltips, week strip, rolling counters). Curve: `Curves.easeOutCubic`.
- **250 ms enter / 150 ms exit (up to 400–500 ms for full drawers):** Bottom sheets, modals, drawers.
- **400–650 ms:** Route & Hero transitions. Curve: `Curves.easeInOutCubic`.
- **700–1200 ms:** Master entrance choreography (Splash Screen / Onboarding). Curve: `Curves.easeOutBack` or `Curves.easeOutExpo`.

---

## 4. Vector-First Brand Assets & Splash Choreography

1. **Vector-First (`CustomPainter`, SVG, Canvas):** Render logos, icons, and brand marks via pure vector (`CustomPainter` / inline SVG) so they remain crisp from `320px` budget phones to QHD/Retina displays. Avoid raster bitmaps for functional icons.
2. **Project Palette Alignment:** Derive gradient anchors, accents, and contrast tokens from the active project's design system (e.g., `DESIGN.md` or CSS variables) rather than generic rainbow/neon gradients.
3. **5-Phase Splash Choreography (`0–2600ms`, optional for consumer apps):**
   - `0–350ms`: Brand background surface/gradient with soft ambient glow (`pointer-events: none` on web).
   - `200–700ms`: Brand mark `ScaleTransition` (`0.78 -> 1.0`) + `FadeTransition` (`Curves.easeOutBack` / snappy `ease-out`).
   - `450–900ms`: Title & tagline slide up `12–16px` (`Curves.easeOutCubic`).
   - `700–1200ms`: Footer metadata/trust badges fade in.
   - `2200–2600ms`: Subtle haptic feedback (mobile) + smooth route transition.

---

## 5. Adaptive Execution Protocol & Verification

1. **Inspect & Map:** Read the target screen/component first. Map `Target Widget/Section -> Primitive -> Duration/Parameter -> Reduced Motion Fallback`.
2. **Use Native Primitives First:**
   - In **Flutter**, prefer built-in `Hero`, `AnimatedSwitcher`, `AnimatedSize`, `AnimatedContainer`, `TweenAnimationBuilder`, `AnimationStyle`, and the project's existing shared motion helpers if present. Wrap continuous/looping animations (pulsing dots, Rive, `CustomPainter`) in `RepaintBoundary`, and pair state commits (toggle, checklist done, snap) with `HapticFeedback.selectionClick()` or `lightImpact()`.
   - On **Web**, prefer browser-native **View Transitions API** (`document.startViewTransition`) and **CSS Scroll-Driven Animations** (`animation-timeline: scroll()` / `view()`) before pulling in JS; use `motion/react` for interactive UI primitives, `@formkit/auto-animate` for zero-config list reordering, and `gsap.matchMedia()` only for complex desktop scroll choreography.
   - Copy-paste patterns for Flutter, Web/CSS, GSAP ScrollTrigger, Productivity Micro-Interactions, Gesture Physics, Native Browser Motion, and the integrated engines (`Motion`, `Flutter Animate`, `React Native Reanimated`, `Rive`) are in [implementations.md](./references/implementations.md).
3. **Verify (60–120fps Performance Budget):**
   - Confirm `MediaQuery.disableAnimationsOf(context)` / `prefers-reduced-motion: reduce` / `useReducedMotion()` on every spatial, pulsing, or scroll animation.
   - Confirm `FontFeature.tabularFigures()` / `tabular-nums` on every rolling number or currency counter.
   - Confirm no `BackdropFilter` / `backdrop-filter: blur()` inside scrolling lists or per-frame animated elements, and no permanent `will-change` across large lists.
   - Confirm `320px` narrow-screen overflow immunity (`Expanded` / `Flexible` / `FittedBox`).
   - Run project checks (`flutter analyze && flutter test` or `npm run build`) with zero warnings/errors.

---

## 6. Integrated Motion Engine Stack (`/root/motion-repos`)

Use these 4 installed reference repositories as the canonical engine layer when native CSS/implicit widgets are not enough:

| Platform / Role | Repository (Local Path) | Package / Version | Best For | Mandatory Guardrail |
| :--- | :--- | :--- | :--- | :--- |
| **Web (React / JS)** | `motiondivision/motion` ([`/root/motion-repos/motion`](file:///root/motion-repos/motion)) | `motion` (`motion/react`) | Declarative UI transitions, `AnimatePresence` (250/150ms), `layoutId` shared elements, drag/tap gestures, springs | Wrap app in `<MotionConfig reducedMotion="user">` or check `useReducedMotion()`; animate `transform`/`opacity` only |
| **Mobile (Flutter)** | `gskinner/flutter_animate` ([`/root/motion-repos/flutter_animate`](file:///root/motion-repos/flutter_animate)) | `flutter_animate` (`4.5.2`) | Chainable widget effects (`.animate().fadeIn().slideY()`), staggered lists, shimmer/tint without `AnimationController` boilerplate | Pass `target: shouldReduceMotion(context) ? 1 : null` or `Duration.zero`; cap stagger at `<= 8` items (`40ms`/item) |
| **Mobile (React Native)** | `software-mansion/react-native-reanimated` ([`/root/motion-repos/react-native-reanimated`](file:///root/motion-repos/react-native-reanimated)) | `react-native-reanimated` (`4.10.0-main`) | 60–120 FPS UI-thread worklets (`useSharedValue`, `useAnimatedStyle`, `withSpring`, layout entering/exiting) | Check `useReducedMotion()` before triggering `withSpring`/`withTiming`; keep heavy logic on UI worklet thread |
| **Cross-Platform Vector & State Machine** | `rive-app` ([`/root/motion-repos/rive-flutter`](file:///root/motion-repos/rive-flutter) & [`/root/motion-repos/rive-react`](file:///root/motion-repos/rive-react)) | `rive` (`0.15.0`) / `rive-react` (`4.45.0`) | Interactive `.riv` mascots, state-machine buttons, icons, and vector scenes shared across Web, Flutter & RN | Keep `.riv` state machines responsive (0ms input lag); pause or snap to static end state when reduced motion is enabled |
| **Web Native (Zero-JS)** | Browser APIs | `View Transitions API` & CSS `animation-timeline` | Page/route cross-fades & shared elements (`startViewTransition`), scroll progress & reveal (`scroll()`/`view()`) | Feature-detect `@supports (animation-timeline: view())` and wrap in `prefers-reduced-motion: no-preference` |
| **Web Zero-Config Lists** | `@formkit/auto-animate` | `@formkit/auto-animate` (~2KB) | Instant add/remove/reorder animations for admin tables, filters, and accordions | Disable or keep default short duration; skip on huge virtualized lists |

---

## 7. Companion UI/UX Pre-Flight (`ui-ux-pro-max` + `impeccable` + `antislop`)

Motion works best on top of clear hierarchy, accessible contrast, and stable layout tokens. Pair `motion-design` with [`ui-ux-pro-max`](file:///root/.gemini/config/skills/ui-ux-pro-max/SKILL.md), [`impeccable`](file:///root/.gemini/config/skills/impeccable/SKILL.md), and `antislop-*` in 3 steps before animating new screens or major redesigns:

1. **Sync `impeccable` Mode → `motion-design` Surface:**
   - **`Operate`** (Apps, Dashboards, Admin, POS) → `Mobile App / Transactional UI` or `Dashboard / Admin CMS` (scanability first; zero parallax or scroll-hijacking).
   - **`Persuade`** (Landing pages, Pricing, Campaigns) → `Web Marketing / Landing Page` (narrative pacing; desktop-only parallax/pinned/horizontal scroll).
   - **`Read`** (Docs, Guides, Help) → Minimal motion only (instant disclosures, `150ms` transitions).
   - **`Experience`** (Portfolios, Showcases) → Expressive choreography with full `Reduced Motion` fallback.
2. **Generate / Verify Design System (`ui-ux-pro-max`):**
   - Run `python3 /root/.gemini/config/skills/ui-ux-pro-max/scripts/search.py "<domain/screen>" --design-system -p "<Project>"` (or `--stack flutter|react|nextjs`) to lock in palette tokens, typography pairing, and layout pattern.
   - Query local datasets on demand: `data/styles.csv`, `data/colors.csv`, `data/typography.csv`, `data/ux-guidelines.csv`, `data/motion.csv`, and `data/stacks/`.
3. **Craft Floor & Pre-Motion Gates (`impeccable` + `antislop-*`):**
   - Run `impeccable context` and honor `impeccable/reference/craft-floor.md` when creating or refining UI.
   - **Accessibility & Touch:** `>= 4.5:1` text contrast (`antislop-human`), visible focus rings, and `>= 44×44px` tap targets before adding tactile scale/spring feedback.
   - **Anti-Slop Layout:** No nested "card-in-card" clutter, `320px–375px` overflow immunity (`antislop-layoutmobile`), SVG/vector icons only (no emoji icons), and `CLS < 0.1`.

---

## 8. Character Mascots, Empty States & Illustrated Icon Shells

When designing brand mascots, empty/success/error state illustrations, or superapp icon grids, follow the full guide in [character-illustration.md](./references/character-illustration.md):

- **Anatomy & Vector Rigging:** Keep semi-chibi `1 : 2.2` head-to-body ratio with clean geometric primitives (circles, capsules, squircles) and consistent `1.5–2.0px` dark anchor strokes (`#0F172A`). Avoid glossy 3D AI-slop characters.
- **5-Mood UI Motion Matrix:**
  - *Onboarding / Welcome:* soft floating bob (`1800ms` loop, `±4px`).
  - *Success:* scale bounce `Curves.easeOutBack` (`400ms`).
  - *Searching / Tracking:* horizontal breathing loop (`1200ms`).
  - *Empty State:* gentle fade-in translate (`300ms`).
  - *Error / Offline:* single light head-shake (`400ms`).
  - Always wrap looping character painters in `RepaintBoundary` and stop/snap animations on `Reduced Motion`.
- **Stylized Icon Shells:** Use `BorderRadius.circular(16)` containers (`>= 54×54px` tap target), ~10% tinted semantic background, high-contrast Material 3 or 2-color vector silhouettes, and bold `12px` labels for outdoor daylight readability.
- **Reference Case:** Includes the P-Go SuperApp *"Si Pego"* mascot system, 5-role vertical roster, palette tokens, and starter Flutter `PGoCharacterWidget` (`CustomPainter`).
