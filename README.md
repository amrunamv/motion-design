# Motion Design & UI/UX Craft Skill (`motion-design`)

Unified global UI motion, micro-interaction, and scroll choreography skill for **Flutter**, **React Native**, and **Web**, integrated with a complete UI/UX pre-flight pipeline (**`ui-ux-pro-max` + `impeccable` + `antislop`**).

## Repository Contents

- [`SKILL.md`](SKILL.md) — Core motion rules, surface context matrix, M3 Expressive / Apple Fluid / Web Craft principles, timing scale, GPU/VRAM performance budget, integrated engine stack, UI/UX pre-flight, and character mascot summary.
- [`references/implementations.md`](references/implementations.md) — Copy-paste production patterns for Flutter, Web/CSS, GSAP ScrollTrigger, `motion/react`, `flutter_animate`, `react-native-reanimated`, `rive`, browser-native `View Transitions` & `animation-timeline`, gesture physics, `clip-path` tab blends, and smart tooltip group delays.
- [`references/character-illustration.md`](references/character-illustration.md) — Character mascot anatomy (`1:2.2`), 5-mood UI motion matrix, stylized icon shell grid, P-Go *"Si Pego"* roster reference, and Flutter `CustomPainter` widget.

## End-to-End UI/UX + Motion Pipeline

| Stage | Skill | Role & Tools |
| :--- | :--- | :--- |
| **1. Mode & Direction** | **`impeccable`** | Sync mode (`Operate`, `Persuade`, `Read`, `Experience`), run `impeccable context`, and enforce `reference/craft-floor.md`. |
| **2. Design System** | **`ui-ux-pro-max`** | Generate palette tokens, typography pairing, and layout pattern via `scripts/search.py --design-system` + local CSV datasets (`styles.csv`, `colors.csv`, `typography.csv`, `ux-guidelines.csv`, `motion.csv`). |
| **3. Quality & A11y Gates** | **`impeccable` + `antislop-*`** | Enforce `>= 4.5:1` contrast (`antislop-human`), `>= 44×44px` tap targets, `320px–375px` overflow immunity (`antislop-layoutmobile`), vector/SVG icons only, zero card-in-card clutter, and `CLS < 0.1`. |
| **4. Motion & Physics** | **`motion-design`** | Layer purposeful 60–120fps motion primitives on top of the verified UI with mandatory `Reduced Motion` guards. |

## Integrated Motion Stack

| Platform | Engine / Standard | Key Primitives |
| :--- | :--- | :--- |
| **Web (React / JS)** | `motiondivision/motion`, `@formkit/auto-animate`, GSAP `ScrollTrigger`, Browser-Native (`View Transitions API`, `animation-timeline`) | `AnimatePresence` (250/150ms), `layoutId`, `clip-path`, `drag` velocity, `prefers-reduced-motion` |
| **Mobile (Flutter)** | Native Flutter + `gskinner/flutter_animate` | `TactilePressScale`, `RollingCounterText` (`tabularFigures`), `RepaintBoundary`, `HapticFeedback`, `MediaQuery.disableAnimationsOf` |
| **Mobile (React Native)** | `software-mansion/react-native-reanimated` + `react-native-gesture-handler` | UI-thread worklets (`useSharedValue`, `withSpring` + `velocity`, `Gesture.Pan`, `useReducedMotion`) |
| **Cross-Platform Vector** | `rive-app` (`rive-flutter` & `rive-react`) | Interactive `.riv` state machines across Web, Flutter, and React Native |
