# Framework Implementation Reference

## 1. Flutter Reference Patterns

### Reduced Motion Helper
```dart
bool shouldReduceMotion(BuildContext context) =>
    MediaQuery.disableAnimationsOf(context);
```

### Shared Element
```dart
Hero(
  tag: 'series-cover-${series.id}',
  child: ClipRRect(
    borderRadius: BorderRadius.circular(12),
    child: Image.network(series.coverUrl, fit: BoxFit.cover),
  ),
)
```

### Spring Physics Button Feedback
```dart
// Subtle tactile press: 120ms settle, no cartoonish bounce.
AnimatedScale(
  scale: isPressed ? 0.97 : 1.0,
  duration: shouldReduceMotion(context) ? Duration.zero : const Duration(milliseconds: 140),
  curve: Curves.easeOutBack,
  child: child,
)
```

### Morph (Button -> Loading -> Checkmark)
```dart
AnimatedSwitcher(
  duration: shouldReduceMotion(context) ? Duration.zero : const Duration(milliseconds: 200),
  transitionBuilder: (child, anim) => FadeTransition(
    opacity: anim,
    child: ScaleTransition(scale: Tween(begin: 0.9, end: 1.0).animate(anim), child: child),
  ),
  child: switch (state) {
    ActionState.idle => const Text('Simpan', key: ValueKey('idle')),
    ActionState.loading => const SizedBox(
        key: ValueKey('loading'),
        width: 18,
        height: 18,
        child: CircularProgressIndicator(strokeWidth: 2),
      ),
    ActionState.done => const Icon(Icons.check_rounded, key: ValueKey('done')),
  },
)
```

### Stagger (40ms Step, Capped)
```dart
final delayMs = shouldReduceMotion(context) ? 0 : (index.clamp(0, 8) * 40);
```

### Layout Animation
```dart
AnimatedSize(
  duration: shouldReduceMotion(context) ? Duration.zero : const Duration(milliseconds: 220),
  curve: Curves.easeOutCubic,
  alignment: Alignment.topCenter,
  child: expandableContent,
)
```

### Rolling Numbers (Tabular Figures)
```dart
TweenAnimationBuilder<int>(
  tween: IntTween(begin: previousValue, end: currentValue),
  duration: shouldReduceMotion(context) ? Duration.zero : const Duration(milliseconds: 350),
  curve: Curves.easeOutCubic,
  builder: (context, value, _) => Text(
    '$value',
    style: const TextStyle(
      fontWeight: FontWeight.w800,
      fontFeatures: [FontFeature.tabularFigures()],
    ),
  ),
)
```

### Asymmetric Exit Animation (250ms Enter / 150ms Exit)
```dart
showModalBottomSheet<T>(
  context: context,
  sheetAnimationStyle: shouldReduceMotion(context)
      ? AnimationStyle.noAnimation
      : const AnimationStyle(
          duration: Duration(milliseconds: 250),
          reverseDuration: Duration(milliseconds: 150),
        ),
  builder: (_) => const MyBottomSheet(),
);
```

---

## 2. Web / CSS / React Reference Patterns

```css
/* Asymmetric modal enter/exit + Reduced motion fallback */
.sheet-enter {
  animation: sheetIn 250ms cubic-bezier(0.22, 1, 0.36, 1) forwards;
}
.sheet-exit {
  animation: sheetOut 150ms cubic-bezier(0.4, 0, 1, 1) forwards;
}
.tabular-counter {
  font-variant-numeric: tabular-nums;
}
.stagger-item {
  animation: fadeSlideUp 220ms cubic-bezier(0.22, 1, 0.36, 1) both;
  animation-delay: calc(min(var(--i, 0), 8) * 40ms);
}

@media (prefers-reduced-motion: reduce) {
  .sheet-enter,
  .sheet-exit,
  .stagger-item {
    animation-name: simpleFade;
    animation-duration: 120ms;
    animation-delay: 0ms;
  }
}
```

---

## 3. Web Scroll Choreography (GSAP ScrollTrigger + Reduced Motion)

Always wrap ScrollTrigger setups in `gsap.matchMedia()` so mobile viewports and `prefers-reduced-motion: reduce` degrade cleanly without pinning traps or horizontal overflow.

```ts
import gsap from 'gsap';
import { ScrollTrigger } from 'gsap/ScrollTrigger';

gsap.registerPlugin(ScrollTrigger);

export function initScrollChoreography(root: HTMLElement) {
  const mm = gsap.matchMedia();

  mm.add(
    {
      isDesktop: '(min-width: 768px)',
      reduceMotion: '(prefers-reduced-motion: reduce)',
    },
    (context) => {
      const { isDesktop, reduceMotion } = context.conditions!;
      if (reduceMotion) return; // Static vertical layout fallback

      // 1. Parallax (background 0.3x vs foreground 1.0x)
      gsap.to(root.querySelectorAll('[data-parallax="bg"]'), {
        yPercent: -30,
        ease: 'none',
        scrollTrigger: {
          trigger: root.querySelector('[data-parallax-section]'),
          start: 'top bottom',
          end: 'bottom top',
          scrub: true,
        },
      });

      // 2. Pinned Section (3 stages)
      const stages = gsap.utils.toArray<HTMLElement>('[data-pin-stage]', root);
      if (stages.length > 0) {
        const tl = gsap.timeline({
          scrollTrigger: {
            trigger: root.querySelector('[data-pin-section]'),
            pin: true,
            scrub: 0.6,
            end: () => `+=${stages.length * 400}`,
          },
        });
        stages.forEach((stage, idx) => {
          if (idx > 0) {
            tl.fromTo(stage, { autoAlpha: 0, y: 16 }, { autoAlpha: 1, y: 0 });
          }
        });
      }

      // 3. Horizontal Scroll (desktop vertical scroll -> horizontal track; mobile falls back to touch scroll)
      const track = root.querySelector<HTMLElement>('[data-horizontal-track]');
      if (isDesktop && track) {
        gsap.to(track, {
          x: () => -(track.scrollWidth - track.parentElement!.clientWidth),
          ease: 'none',
          scrollTrigger: {
            trigger: track.parentElement,
            pin: true,
            scrub: 0.5,
            end: () => `+=${track.scrollWidth}`,
            invalidateOnRefresh: true,
          },
        });
      }
    },
  );

  return () => mm.revert();
}
```

---

## 4. Productivity & Focus Micro-Interactions (Mobile & Web)

### Flutter Patterns
- **Sliding Week Strip:** 7-day `Expanded` row with `AnimatedContainer` (`220ms`, `Curves.easeOutCubic`) morphing the active calendar-tab header + surface card + indicator dot, paired with subtle tactile press (`scale: 0.94`, `115ms`).
- **Focus Now Hero Banner:** High-contrast hero card with a single `AnimationController` (`1100ms` `repeat(reverse: true)`) for the live status dot (stopped when `MediaQuery.disableAnimationsOf(context)` is true), `AnimatedSwitcher` (`220ms`) for title swaps, and `TweenAnimationBuilder<int>` (`FontFeature.tabularFigures()`) for `X of Y` progress counts.
- **Checklist Morph & Animated Strikethrough:**
  - Circle morph: `160ms` `AnimatedContainer` + `150ms` `AnimatedScale` (`Curves.easeOutBack`) on check icon.
  - Strikethrough: `200ms` `AnimatedFractionallySizedBox(widthFactor: isDone ? 1.0 : 0.0)` drawing a `1.5–1.6px` line over text, paired with `AnimatedOpacity(opacity: isDone ? 0.55 : 1.0)`.

### Web / CSS Patterns
```css
/* Animated left-to-right strikethrough without layout shift */
.task-label {
  position: relative;
  display: inline-block;
  transition: opacity 180ms cubic-bezier(0.22, 1, 0.36, 1);
}
.task-label::after {
  content: "";
  position: absolute;
  left: 0;
  top: 50%;
  width: 100%;
  height: 1.5px;
  background: currentColor;
  transform: scaleX(0);
  transform-origin: left center;
  transition: transform 200ms cubic-bezier(0.22, 1, 0.36, 1);
}
.task-item[data-done="true"] .task-label {
  opacity: 0.55;
}
.task-item[data-done="true"] .task-label::after {
  transform: scaleX(1);
}

@media (prefers-reduced-motion: reduce) {
  .task-label,
  .task-label::after {
    transition-duration: 0ms;
  }
}
```

---

## 5. Industry Spring Tokens & Web Craft Snippets

### Material 3 Expressive CSS Equivalents & Web Craft
```css
:root {
  /* M3 Expressive Spatial Curves (movement, scale, layout) */
  --spring-spatial-fast: cubic-bezier(0.42, 1.67, 0.21, 0.90);    /* ~350ms */
  --spring-spatial-default: cubic-bezier(0.38, 1.21, 0.22, 1.00); /* ~500ms */
  /* Snappy Web Ease-Out (modals, popovers, toasts) */
  --ease-out-snappy: cubic-bezier(0.22, 1, 0.36, 1);
}

.popover-enter {
  transform-origin: top right; /* Match trigger origin */
  animation: popIn 180ms var(--ease-out-snappy) forwards;
}

@keyframes popIn {
  from {
    opacity: 0;
    transform: scale(0.94) translateY(-4px); /* Never scale(0) */
  }
  to {
    opacity: 1;
    transform: scale(1) translateY(0);
  }
}

/* Decorative ambient layers must never hijack clicks */
.ambient-glow {
  pointer-events: none;
}
```

### Flutter `SpringSimulation` (Interruptible Velocity Handoff)
```dart
import 'package:flutter/physics.dart';

// M3 Default Spatial Spring (~dampingRatio 0.8, stiffness 380)
final spatialSpring = SpringDescription.withDampingRatio(
  mass: 1.0,
  stiffness: 380.0,
  ratio: 0.8,
);

// Hand off gesture release velocity seamlessly:
// controller.animateWith(SpringSimulation(spatialSpring, current, target, normalizedVelocity));
```

---

## 6. Integrated Engine Patterns (`/root/motion-repos`)

### A. Web (`motion/react` — `/root/motion-repos/motion`)
```tsx
import { AnimatePresence, MotionConfig, motion, useReducedMotion } from "motion/react";

export function MotionAppShell({ children }: { children: React.ReactNode }) {
  return <MotionConfig reducedMotion="user">{children}</MotionConfig>;
}

export function AsymmetricSheet({ open, onClose, children }: { open: boolean; onClose: () => void; children: React.ReactNode }) {
  const reduce = useReducedMotion();
  return (
    <AnimatePresence>
      {open && (
        <motion.div
          initial={reduce ? { opacity: 0 } : { opacity: 0, y: 16, scale: 0.96 }}
          animate={{ opacity: 1, y: 0, scale: 1, transition: { duration: 0.25, ease: [0.22, 1, 0.36, 1] } }}
          exit={reduce ? { opacity: 0, transition: { duration: 0.1 } } : { opacity: 0, y: 10, scale: 0.97, transition: { duration: 0.15, ease: [0.4, 0, 1, 1] } }}
        >
          {children}
        </motion.div>
      )}
    </AnimatePresence>
  );
}
```

### B. Flutter (`flutter_animate` — `/root/motion-repos/flutter_animate`)
```dart
import 'package:flutter_animate/flutter_animate.dart';

// Chainable stagger entrance with mandatory Reduced Motion guard & 8-item cap
Widget buildStaggeredCard(BuildContext context, int index, Widget child) {
  final reduce = MediaQuery.disableAnimationsOf(context);
  if (reduce) return child;
  final delay = (index.clamp(0, 8) * 40).ms;
  return child
      .animate(delay: delay)
      .fadeIn(duration: 220.ms, curve: Curves.easeOutCubic)
      .slideY(begin: 0.06, end: 0, duration: 220.ms, curve: Curves.easeOutCubic);
}
```

### C. React Native (`react-native-reanimated` — `/root/motion-repos/react-native-reanimated`)
```tsx
import Animated, { useAnimatedStyle, useReducedMotion, useSharedValue, withSpring } from "react-native-reanimated";

export function useTactilePress() {
  const reduce = useReducedMotion();
  const scale = useSharedValue(1);
  const style = useAnimatedStyle(() => ({ transform: [{ scale: scale.value }] }));
  const onPressIn = () => {
    scale.value = reduce ? 0.98 : withSpring(0.97, { damping: 18, stiffness: 380 });
  };
  const onPressOut = () => {
    scale.value = reduce ? 1 : withSpring(1, { damping: 18, stiffness: 380 });
  };
  return { style, onPressIn, onPressOut };
}
```

### D. Cross-Platform Interactive Vector (`rive` — `/root/motion-repos/rive-flutter` & `rive-react`)
```tsx
// Web (rive-react)
import { useRive, useStateMachineInput } from "@rive-app/react-canvas";

export function InteractiveRiveBadge() {
  const { rive, RiveComponent } = useRive({
    src: "/animations/badge.riv",
    stateMachines: "BadgeSM",
    autoplay: true,
  });
  const activeInput = useStateMachineInput(rive, "BadgeSM", "isActive");
  return <RiveComponent onClick={() => activeInput && (activeInput.value = !activeInput.value)} />;
}
```
```dart
// Flutter (rive 0.15+)
import 'package:rive/rive.dart';

// Load .riv via RiveWidgetBuilder / StateMachineController and trigger boolean/number inputs
// directly on user tap while keeping zero-latency visual feedback.
```

---

## 7. Browser-Native Web, Gesture Physics, Shared Elements & Performance Guardrails

### A. Browser-Native Scroll-Driven & View Transitions (Zero-JS)
```css
@media (prefers-reduced-motion: no-preference) {
  @supports (animation-timeline: scroll()) {
    .scroll-progress {
      transform-origin: left center;
      animation: growX linear both;
      animation-timeline: scroll(root block);
    }
  }
}

@keyframes growX {
  from { transform: scaleX(0); }
  to { transform: scaleX(1); }
}
```
```ts
// Route / state transition with graceful fallback
export function transitionView(updateDom: () => void) {
  const reduce = window.matchMedia("(prefers-reduced-motion: reduce)").matches;
  if (reduce || !("startViewTransition" in document)) {
    updateDom();
    return;
  }
  (document as Document & { startViewTransition: (cb: () => void) => void }).startViewTransition(updateDom);
}
```

### B. Web Shared Element (`layoutId`), Swipe Dismiss & Rolling Numbers (`motion/react`)
```tsx
import { motion, useReducedMotion } from "motion/react";

// Shared active pill across tabs
export function SharedTabPill() {
  return <motion.div layoutId="active-tab-pill" transition={{ type: "spring", stiffness: 380, damping: 30 }} />;
}

// Velocity-aware swipe-to-dismiss card
export function SwipeDismissCard({ onDismiss, children }: { onDismiss: () => void; children: React.ReactNode }) {
  const reduce = useReducedMotion();
  return (
    <motion.div
      drag={reduce ? false : "y"}
      dragConstraints={{ top: 0, bottom: 240 }}
      dragElastic={0.2}
      onDragEnd={(_, info) => {
        if (info.offset.y > 100 || info.velocity.y > 500) onDismiss();
      }}
    >
      {children}
    </motion.div>
  );
}
```

### C. React Native Gesture Physics & Shared Element (`reanimated` + `gesture-handler`)
```tsx
import { Gesture, GestureDetector } from "react-native-gesture-handler";
import Animated, { runOnJS, useAnimatedStyle, useReducedMotion, useSharedValue, withSpring } from "react-native-reanimated";

export function SwipeDismissSheet({ onDismiss, children }: { onDismiss: () => void; children: React.ReactNode }) {
  const reduce = useReducedMotion();
  const translateY = useSharedValue(0);

  const pan = Gesture.Pan()
    .onUpdate((e) => {
      if (e.translationY > 0) translateY.value = e.translationY;
    })
    .onEnd((e) => {
      if (e.translationY > 120 || e.velocityY > 700) {
        runOnJS(onDismiss)();
      } else {
        translateY.value = reduce ? 0 : withSpring(0, { damping: 22, stiffness: 320, velocity: e.velocityY });
      }
    });

  const style = useAnimatedStyle(() => ({ transform: [{ translateY: translateY.value }] }));
  return (
    <GestureDetector gesture={pan}>
      <Animated.View style={style}>{children}</Animated.View>
    </GestureDetector>
  );
}
```

### D. Flutter `RepaintBoundary` & Haptic Pairing
```dart
import 'package:flutter/services.dart';

// Isolate continuous animations from parent tree + pair state commits with light haptics
RepaintBoundary(
  child: GestureDetector(
    onTap: () {
      HapticFeedback.selectionClick();
      onCommit();
    },
    child: animatedBadge,
  ),
)
```

### E. Web Micro-Craft: `clip-path` Tab Blend & Smart Tooltip Group (`emilkowalski` Pattern)
```css
/* Zero-layout-shift tab highlight using clip-path */
.tab-overlay {
  clip-path: inset(0 75% 0 0 round 999px);
  transition: clip-path 220ms cubic-bezier(0.22, 1, 0.36, 1);
}

@media (prefers-reduced-motion: reduce) {
  .tab-overlay {
    transition-duration: 0ms;
  }
}
```
```tsx
// Smart Tooltip Group: delay first hover (~350ms), instant (0ms) for subsequent hovers
export function useTooltipGroupDelay(isAnyOpen: boolean) {
  return isAnyOpen ? 0 : 350;
}
```
