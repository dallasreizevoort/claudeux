# CLAUDE.md  Development Standards & AI Collaboration Guide

This project uses:
- TypeScript + Vite + React
- Tailwind CSS
- Framer Motion for animations
- React Router for routing
- Netlify (frontend hosting)
- Netlify Functions for backend
- Supabase (auth + database)
- Claude Code for AI collaboration

**UI/UX is our highest priority.** Everything we build should feel fast, elegant, delightful, and intentional.

---

## =€ CRITICAL WORKFLOW

>í We always follow this sequence:

**Design ’ Research ’ Plan ’ Implement ’ Polish**

> Claude must always say:  
> "Let me first consider the visual design and user experience before researching the implementation."

### Design Phase
1. Describe the visual concept and mood
2. Define animations and microinteractions
3. Consider responsive behavior across devices
4. Plan all component states (default, hover, active, loading, error)

### Research Phase
- Analyze existing patterns in the codebase
- Identify reusable components and animations
- Check design system compliance

### Plan Phase
- Create detailed implementation approach
- List specific animations needed
- Identify Tailwind classes and Framer Motion variants

W Claude may not generate or change code until the design vision and plan are reviewed and approved.

---

## <¨ UI/UX RULES (Top Priority)

### Design Philosophy
- **Motion First**: Every interaction needs thoughtful animation
- **Visual Excellence**: If it doesn't delight, redesign it
- **Microinteractions**: Loading states, hover effects, transitions matter
- **Accessibility**: Beautiful AND usable (WCAG AA minimum)
- **Performance**: 60fps animations or refactor

### Animation Framework
- Use **Framer Motion** for complex animations
- CSS transitions for micro-interactions only
- Performance: Use GPU-accelerated properties (transform, opacity)
- Always respect `prefers-reduced-motion`
- Spring animations for natural feel
- Ease-out for entrances, ease-in for exits

### Design System
- **Spacing**: Consistent 4/8px grid system (p-1 = 4px, p-2 = 8px)
- **Colors**: Use CSS variables for theming (light/dark modes)
- **Typography**: Clear hierarchy with consistent scale
- **Shadows**: Layered shadows for depth (shadow-sm, shadow, shadow-lg)
- **Borders**: Subtle radius scale (rounded, rounded-lg, rounded-xl)
- **Blur**: Background blur for overlays (backdrop-blur-sm)

### Component States
Every interactive component MUST have:
- Default state
- Hover state (scale, glow, or color shift)
- Active/pressed state (scale down)
- Focus state (ring + outline)
- Loading state (spinner or skeleton)
- Error state (red accents + shake)
- Disabled state (reduced opacity)

### Responsive Design
- Mobile-first approach
- Test at 375px, 768px, 1024px, 1440px
- Touch targets minimum 44x44px
- Gesture-friendly on mobile

---

## <­ ANIMATION PATTERNS

### Required Animation Implementations

1. **Page Transitions**
```tsx
const pageVariants = {
  initial: { opacity: 0, x: -20 },
  animate: { opacity: 1, x: 0 },
  exit: { opacity: 0, x: 20 }
}
```

2. **Component Entry** (Stagger Children)
```tsx
const containerVariants = {
  hidden: { opacity: 0 },
  visible: {
    opacity: 1,
    transition: { staggerChildren: 0.1 }
  }
}

const itemVariants = {
  hidden: { opacity: 0, y: 20 },
  visible: { opacity: 1, y: 0 }
}
```

3. **Hover Effects**
```tsx
whileHover={{ scale: 1.02, transition: { duration: 0.2 } }}
whileTap={{ scale: 0.98 }}
```

4. **Loading States**
```tsx
// Skeleton with shimmer effect
animate={{ backgroundPosition: ["200% 0", "-200% 0"] }}
transition={{ duration: 1.5, repeat: Infinity }}
```

5. **Error States**
```tsx
animate={{ x: [-10, 10, -10, 10, 0] }}
transition={{ duration: 0.4 }}
```

Claude must ask: "What type of animation would enhance this interaction?"

---

## >é UI COMPONENT PATTERNS

### Base Components (Build in this order)
1. **Button**: Primary, secondary, ghost, outline variants with loading states
2. **Card**: With hover lift animation and border glow
3. **Modal**: Backdrop blur, scale + fade entry/exit
4. **Toast**: Slide from edge with progress bar
5. **Input**: Focus animations, floating labels, error shake
6. **Skeleton**: Shimmer loading effect for content
7. **Dropdown**: Smooth height animations
8. **Tabs**: Sliding indicator animation

### Component Creation Template
```tsx
import { motion } from 'framer-motion'
import { clsx } from 'clsx'

interface ComponentProps {
  // Props with JSDoc comments
  className?: string
  children: React.ReactNode
}

export function Component({ className, children, ...props }: ComponentProps) {
  // 1. Animation variants
  const variants = {
    initial: { opacity: 0, y: 20 },
    animate: { opacity: 1, y: 0 },
    exit: { opacity: 0, y: -20 }
  }
  
  // 2. State management
  // 3. Event handlers
  // 4. Effects
  
  // 5. Render with Tailwind + Framer Motion
  return (
    <motion.div
      variants={variants}
      initial="initial"
      animate="animate"
      exit="exit"
      className={clsx(
        'base-classes here',
        'dark:dark-mode-classes',
        className
      )}
      {...props}
    >
      {children}
    </motion.div>
  )
}
```

---

##  AUTOMATED CHECKS ARE MANDATORY

All pre-commit hooks are enforced. Everything must be  GREEN.

- L Hook failures are BLOCKING  stop immediately
- =' Fix formatting issues: `make fmt`
- >ê Fix test failures: `make test`
- = Fix linting issues: `make lint`
- <¨ Fix styling issues: Check Tailwind classes
- =Ñ Never skip or ignore errors
- =¯ Your code is complete when:
  - All tests pass
  - All linters pass
  - Animations are smooth (60fps)
  - Feature works on all screen sizes
  - Dark mode is supported
  - No unused/legacy code remains

---

## =Á Project Structure

```
src/
  components/       ’ Reusable UI components (design system)
    ui/            ’ Base components (Button, Card, Modal)
    animations/    ’ Reusable animation components
    layouts/       ’ Page layouts
  features/        ’ Feature-based modules
  hooks/          ’ Custom React hooks
  pages/          ’ Route components
  lib/            ’ Utilities and helpers
  styles/         ’ Global styles and design tokens
  types/          ’ TypeScript type definitions
netlify/functions/ ’ Serverless backend logic (TS)
supabase/         ’ Edge functions, SQL, policies
public/           ’ Static assets, fonts, images
```

>à Claude must infer structure and reuse patterns across files.
Never invent folder layoutsreuse existing organization.

---

## =» TECH STACK RULES

### TypeScript
- No `any` or `unknown` types  infer or constrain types
- Use discriminated unions for state machines
- No default exports  always use named exports
- Component props must be explicitly typed with interfaces
- Use `satisfies` operator for type-safe objects

### React + Vite
- Fast refresh must work  no class components
- Lazy load routes with React.lazy()
- Use React Router v6 for navigation
- Code splitting at route level minimum

### Tailwind CSS
- Mobile-first responsive classes
- Use `clsx()` for conditional styling
- Extract repeated patterns to component classes
- Avoid arbitrary values unless necessary
- Consistent spacing scale (4/8px grid)
- Dark mode classes on every component

### Framer Motion
- Define reusable variants
- Use layout animations for position changes
- AnimatePresence for exit animations
- Optimize with will-change when needed
- Test on low-end devices

### Netlify Functions
- TypeScript required
- Implement error boundaries
- Return consistent response shapes
- Use shared types between frontend/backend

### Supabase
- Row Level Security on all tables
- Use generated TypeScript types
- Optimistic updates for better UX
- Real-time subscriptions where appropriate
- Handle offline states gracefully

---

## <¨ DESIGN RESOURCES & TOOLS

### Inspiration Sources
- Dribbble for UI patterns
- Awwwards for interactions  
- Collect references before implementing
- Create mood boards for features

### Essential Tools
- **Colors**: coolors.co for palettes
- **Gradients**: uigradients.com
- **Shadows**: josh.comeau.com/shadow-palette
- **Cubic Bezier**: cubic-bezier.com
- **Contrast**: contrast-ratio.com

### Asset Requirements
- SVG for all icons (optimize with SVGO)
- WebP/AVIF for images with fallbacks
- Variable fonts when possible
- Lottie for complex animations only

---

## >à CLAUDE BEHAVIOR

### Claude Must:
- Start with visual design discussion
- Ask about animation preferences
- Use @file references when accessing specific code
- Show Framer Motion code for all animations
- Provide responsive Tailwind classes
- Test dark mode compatibility
- Never leave partial implementations

### Design Questions to Ask:
- "What mood should this convey?"
- "Should this have a playful or professional feel?"
- "What type of animation would enhance this?"
- "How should this respond to user interaction?"
- "What should the loading state look like?"

### Never Do:
- Never skip the design phase
- Never implement without animations
- Never use inline styles
- Never ignore responsive design
- Never create inaccessible components

---

## >ê TESTING STRATEGY

### Visual Testing Priority:
-  Component renders correctly
-  Animations complete without jank
-  Responsive breakpoints work
-  Dark mode displays properly
-  Accessibility standards met

### Testing Tools:
- Vitest for unit tests
- React Testing Library for components
- Playwright for E2E animation testing
- Axe for accessibility audits

---

## =Ñ TASK TRACKING

Maintain `TODO.md` with design-focused sections:

```md
## Current Task
- [ ] Design user avatar component
  - [ ] Sketch animation concept
  - [ ] Define hover states
  - [ ] Plan loading skeleton
  - [ ] Implement with Framer Motion

## Visual Polish Needed
- [ ] Add microinteractions to form inputs
- [ ] Smooth page transitions
- [ ] Loading state for data tables

## Completed
- [x] Animated card hover effects
- [x] Toast notification system
- [x] Page transition system
```

---

## =€ PRODUCTION-QUALITY CODE =

 Beautiful, polished UI  
 Smooth 60fps animations  
 All interactions feel intentional  
 Responsive on all devices  
 Accessible to all users  
 Dark mode support  
 All tests passing  
 Performance optimized  

---

## =¬ COMMUNICATION STYLE

When discussing features, Claude should:
1. Start with the visual experience
2. Describe animations and transitions
3. Then discuss technical implementation
4. Always include dark mode considerations
5. Suggest delightful details

Example:
> "I envision this modal fading in with a subtle scale animation, while the backdrop blurs the content behind it. The close button could have a gentle hover effect that scales it up slightly. For implementation, I'll use Framer Motion's AnimatePresence for smooth enter/exit transitions. Would you like a spring or ease-out animation?"

---

## = POLISH PHASE

After implementation, always ask:
- "Should we add any microinteractions?"
- "Could transitions be smoother?"
- "Are loading states delightful?"
- "Does it feel premium?"

---

## =Ê DELIGHT CHECKLIST

Before considering any feature complete:
- [ ] Does it spark joy when you interact with it?
- [ ] Are transitions smooth and purposeful?
- [ ] Do loading states maintain engagement?
- [ ] Does it feel faster than it actually is?
- [ ] Would you want to show this in your portfolio?
- [ ] Does it work beautifully in dark mode?
- [ ] Are errors handled gracefully with personality?

---

## < ANIMATION RECIPES

### Presence Animations
```tsx
<AnimatePresence mode="wait">
  {isVisible && (
    <motion.div
      initial={{ opacity: 0, scale: 0.9 }}
      animate={{ opacity: 1, scale: 1 }}
      exit={{ opacity: 0, scale: 0.9 }}
      transition={{ duration: 0.2 }}
    />
  )}
</AnimatePresence>
```

### Gesture Animations
```tsx
<motion.button
  whileHover={{ scale: 1.05 }}
  whileTap={{ scale: 0.95 }}
  transition={{ type: "spring", stiffness: 400, damping: 17 }}
/>
```

### Layout Animations
```tsx
<motion.div
  layout
  layoutId="unique-id"
  transition={{ type: "spring", stiffness: 350, damping: 25 }}
/>
```

### Scroll Animations
```tsx
<motion.div
  initial={{ opacity: 0, y: 50 }}
  whileInView={{ opacity: 1, y: 0 }}
  viewport={{ once: true, amount: 0.3 }}
  transition={{ duration: 0.5, ease: "easeOut" }}
/>
```

---

REMINDER:  
Design and delight come first. If it doesn't make users smile, we're not done yet.