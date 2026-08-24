---
name: tailwind-arbitrary-values
description: Avoid Tailwind arbitrary values (square-bracket syntax) when an equivalent preset already exists in the design scale. Arbitrary values are a last resort for truly one-off cases, not a shortcut around the theme.
---

# Tailwind Arbitrary Values

## Purpose
Keep the UI on Tailwind's design scale (spacing, colors, typography, radii, shadows, z-index, breakpoints, etc.). Arbitrary values (`w-[123px]`, `bg-[#3b82f6]`, `top-[17px]`) bypass that scale, break visual consistency, and are harder to theme, refactor, or dark-mode. They're a deliberate escape hatch, not a default habit.

## 🔴 CRITICAL RULE — No Arbitrary Value When a Preset Exists

Before writing `property-[value]`, check whether Tailwind's default scale (or the project's extended `theme`) already has a token that matches or is close enough. If it does, use the preset. Only reach for an arbitrary value when nothing in the scale fits.

```typescript
// ❌ Bad — arbitrary value duplicates an existing preset
<div className="p-[16px] text-[14px] rounded-[6px] shadow-[0_1px_2px_rgba(0,0,0,0.1)]">

// ✅ Correct — use the matching preset
<div className="p-4 text-sm rounded-md shadow-sm">
```

---

## General Rules

### 1. Spacing (padding, margin, gap, width, height)
Tailwind's spacing scale covers almost every common value. Map the pixel value to the closest token instead of hardcoding it.

```typescript
// ❌ Bad
<div className="p-[16px] m-[8px] gap-[24px] w-[32px] h-[32px]" />

// ✅ Correct
<div className="p-4 m-2 gap-6 w-8 h-8" />
```

### 2. Colors
Use theme colors (default palette or project-extended colors/tokens), not raw hex/rgb values, even if the exact hex matches a design file.

```typescript
// ❌ Bad — hardcoded hex that happens to equal an existing token
<button className="bg-[#2563eb] text-[#ffffff] border-[#e5e7eb]">

// ✅ Correct
<button className="bg-blue-600 text-white border-gray-200">

// ✅ Correct — brand color not in the default palette: extend the theme,
// don't sprinkle the raw value across the codebase
<button className="bg-brand text-white">
```

### 3. Font Size, Line Height, Font Weight
```typescript
// ❌ Bad
<p className="text-[14px] leading-[20px] font-[600]">

// ✅ Correct
<p className="text-sm leading-5 font-semibold">
```

### 4. Border Radius, Shadows, Z-Index
```typescript
// ❌ Bad
<div className="rounded-[8px] shadow-[0_4px_6px_rgba(0,0,0,0.1)] z-[50]">

// ✅ Correct
<div className="rounded-lg shadow-md z-50">
```

### 5. Breakpoints and Container Sizes
```typescript
// ❌ Bad
<div className="max-w-[768px]">

// ✅ Correct
<div className="max-w-3xl">
```

### 6. Arbitrary Properties Follow the Same Rule
The same reasoning applies to arbitrary *properties* (`[property:value]`) — if a utility already expresses it, don't reinvent it in brackets.

```typescript
// ❌ Bad
<div className="[display:flex] [align-items:center]">

// ✅ Correct
<div className="flex items-center">
```

---

## When Arbitrary Values Are Acceptable

Arbitrary values exist for real cases the design scale can't express. Use them when the value is genuinely one-off and **no preset is close enough** — don't force-fit a preset that's visibly wrong just to avoid brackets.

```typescript
// ✅ Good — pixel-perfect alignment to a fixed external asset (e.g. a logo, an SVG)
<img className="w-[137px]" src="/partner-logo.svg" />

// ✅ Good — CSS variable driven by JS/runtime state (theming, animation)
<div style={{ ["--progress" as string]: `${percent}%` }} className="w-[var(--progress)]" />

// ✅ Good — a calc() expression with no scale equivalent
<div className="h-[calc(100vh-64px)]">

// ✅ Good — complex grid template with no utility shorthand
<div className="grid grid-cols-[repeat(auto-fill,minmax(120px,1fr))]">
```

### If the "one-off" value keeps repeating
A value used in more than one place is no longer one-off — it's an undeclared design token. Extend `theme` in the Tailwind config instead of copy-pasting the same arbitrary value across components.

```typescript
// ❌ Bad — same arbitrary value repeated across the codebase
<div className="w-[137px]">...</div>
<div className="w-[137px]">...</div>
<div className="w-[137px]">...</div>

// ✅ Correct — promote it to a named token
// tailwind.config.ts
export default {
  theme: {
    extend: {
      spacing: {
        "logo": "137px",
      },
    },
  },
};

<div className="w-logo">...</div>
```

---

## Anti-patterns (Don't do this)

```typescript
// ❌ CRITICAL: arbitrary spacing that matches an existing scale value
<div className="p-[16px]">
// ✅ Correct:
<div className="p-4">

// ❌ CRITICAL: hardcoded hex color instead of the theme palette
<div className="text-[#ef4444]">
// ✅ Correct:
<div className="text-red-500">

// ❌ CRITICAL: arbitrary font size instead of the type scale
<span className="text-[12px]">
// ✅ Correct:
<span className="text-xs">

// ❌ Repeating the same arbitrary value everywhere instead of extending the theme
<div className="max-w-[1180px]">
<div className="max-w-[1180px]">
// ✅ Correct: add `container` or a named `maxWidth` token in the theme, then reuse it
```

## Checklist

- [ ] **Checked the default spacing/color/typography scale before writing an arbitrary value**
- [ ] **No arbitrary value duplicates a preset that already matches or is close enough**
- [ ] **No hardcoded hex/rgb color when a theme color exists**
- [ ] **Arbitrary values are reserved for genuinely one-off cases** (external asset dimensions, `calc()`, CSS variables, complex grid templates)
- [ ] **A repeated arbitrary value is promoted to a theme token**, not copy-pasted across files
- [ ] **Arbitrary properties (`[prop:value]`) are used only when no utility already expresses it**
