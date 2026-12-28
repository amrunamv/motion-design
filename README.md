# Motion Design Skill (`motion-design`)

Unified global UI motion, micro-interaction, and scroll choreography skill for **Flutter**, **React Native**, and **Web**, paired with a strict UI/UX pre-flight pipeline (`ui-ux-pro-max` + `impeccable` + `antislop`).

## Structure

- [`SKILL.md`](SKILL.md) — Core motion rules, surface context matrix, M3 Expressive / Apple Fluid / Web Craft principles, timing scale, GPU/VRAM performance budget, integrated engine stack, and UI/UX pre-flight.
- [`references/implementations.md`](references/implementations.md) — Copy-paste production patterns for Flutter, Web/CSS, GSAP ScrollTrigger, `motion/react`, `flutter_animate`, `react-native-reanimated`, `rive`, browser-native `View Transitions` & `animation-timeline`, gesture physics, `clip-path` tab blends, and smart tooltip group delays.

## Integrated Motion Stack

| Platform | Engine / Standard | Key Primitives |
| :--- | :--- | :--- |
| **Web (React / JS)** | `motiondivision/motion`, `@formkit/auto-animate`, GSAP `ScrollTrigger`, Browser-Native (`View Transitions API`, `animation-timeline`) | `AnimatePresence` (250/150ms), `layoutId`, `clip-path`, `drag` velocity, `prefers-reduced-motion` |
| **Mobile (Flutter)** | Native Flutter + `gskinner/flutter_animate` | `TactilePressScale`, `RollingCounterText` (`tabularFigures`), `RepaintBoundary`, `HapticFeedback`, `MediaQuery.disableAnimationsOf` |
| **Mobile (React Native)** | `software-mansion/react-native-reanimated` + `react-native-gesture-handler` | UI-thread worklets (`useSharedValue`, `withSpring` + `velocity`, `Gesture.Pan`, `useReducedMotion`) |
| **Cross-Platform Vector** | `rive-app` (`rive-flutter` & `rive-react`) | Interactive `.riv` state machines across Web, Flutter, and React Native |

## Companion UI/UX Pre-Flight

Before applying motion to new screens or redesigns:
1. **Sync Mode (`impeccable`)** — Map `Operate`, `Persuade`, `Read`, or `Experience` to the matching `motion-design` surface.
2. **Design System (`ui-ux-pro-max`)** — Lock in palette tokens, typography pairing, and layout patterns.
3. **Quality Gates (`impeccable` + `antislop`)** — Enforce `>= 4.5:1` contrast, `>= 44×44px` tap targets, `320px–375px` overflow immunity, vector icons, and `CLS < 0.1`.
