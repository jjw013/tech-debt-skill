# Accessibility Checklist

Accessibility debt is UI code and configuration that excludes users with disabilities — and silently excludes many able users too (keyboard-only, low bandwidth, loud environments). It is both a values-level obligation and a legal obligation in many jurisdictions (ADA, EAA, Section 508, EN 301 549).

This checklist catches the categories a code reviewer can verify from reading markup/component code. It does not replace manual screen-reader testing or a formal audit — but most a11y debt shows up as patterns this checklist can name.

Every finding cites specific files/components. Findings should reference a WCAG 2.1 criterion when applicable.

---

## 0. Applicability

Run this checklist ONLY when the project has a user-facing UI. Detect by looking for:

- Web UI: `index.html`, React/Vue/Svelte/Angular components (`.tsx`, `.jsx`, `.vue`, `.svelte`), JSX/HTML files.
- Native mobile: iOS (`UIView`/`SwiftUI`), Android (`View`/`Compose`), React Native / Expo / Flutter.
- Desktop GUI: WPF/WinUI, Electron, GTK, Tauri.
- Game UI (Godot, Unity): accessibility is often treated differently — note in the audit whether the game has documented a11y goals; if not, this category is tentative.

If no UI is detected, mark `accessibility` in `categories_skipped` with reason `no UI detected in project`.

**Projects with UI but not in scope for this pack's v1 UI-specific checks:** command-line tools (covered by `documentation-checklist.md` for `--help` clarity), pure backend APIs. Mark them skipped.

---

## 1. Semantic Structure

- [ ] Landmark elements used: `<header>`, `<nav>`, `<main>`, `<aside>`, `<footer>`. Or equivalent ARIA roles in frameworks that don't emit semantic HTML.
- [ ] Only one `<h1>` per page (or top-level view), and heading levels do not skip (`<h1>` → `<h3>` is debt).
- [ ] Lists marked as `<ul>` / `<ol>` / `<dl>`, not `<div>`s with bullet-like styling.
- [ ] Tables with row/column headers use `<thead>`, `<th>`, `scope="col/row"` — not visual-only styling.
- [ ] Forms use `<label>` associated with inputs (`for`/`htmlFor` attribute or nested). No label = no screen-reader identity.

## 2. Interactive Controls

- [ ] Every clickable element is a `<button>`, `<a>`, or native control — NOT a `<div>` / `<span>` with an `onClick`. If it must be non-native, it needs `role="button"` AND `tabIndex="0"` AND keyboard handler for Enter and Space.
- [ ] Links have meaningful text. "Click here" / "Read more" / bare URLs = debt. The link text should make sense out of context (screen readers list links separately).
- [ ] Buttons and links are distinguishable from surrounding text (not just color — underline, weight, or shape).
- [ ] Focus indicators are visible on all interactive elements. No `outline: none` without a replacement.
- [ ] Tab order follows visual/logical order. No positive `tabindex` values (they distort natural order).
- [ ] Custom dropdowns / comboboxes / listboxes follow WAI-ARIA Authoring Practices for those patterns — not ad-hoc roles.

## 3. Images and Media

- [ ] Every `<img>` has an `alt` attribute. Decorative images: `alt=""` (empty, not missing). Content images: descriptive alt text.
- [ ] SVG icons rendered inline have `aria-hidden="true"` if decorative, or `role="img"` + `aria-label` if meaningful.
- [ ] Icon-only buttons have an `aria-label` describing the action (not the icon).
- [ ] Video content has captions (`<track kind="captions">`) and, for non-speech audio cues, audio descriptions.
- [ ] No auto-playing video/audio with sound. If autoplay is required, it's muted.
- [ ] Animated / motion-heavy content respects `prefers-reduced-motion` CSS media query.

## 4. Color and Contrast

- [ ] Text against background meets WCAG AA contrast ratio: 4.5:1 for normal text, 3:1 for large text (18pt+ or 14pt+ bold).
- [ ] Color is not the only conveyor of information (form errors indicated by icon + text, not just red; status pills have text labels, not just green/red).
- [ ] Focus indicators meet 3:1 against adjacent colors.
- [ ] Disabled-state text is still readable (common debt: barely-visible disabled buttons).
- [ ] Dark mode / theme variants are checked against the same contrast rules as light.

## 5. Forms

- [ ] Every input has a label. Placeholder text does not substitute for a label.
- [ ] Required fields marked with `required` attribute AND visible indicator (not just color).
- [ ] Errors associated with fields via `aria-describedby` pointing to an error message, and `aria-invalid="true"` on invalid input.
- [ ] Error messages are descriptive ("Email must include @", not "Invalid").
- [ ] Grouped inputs (radios, checkboxes with a common question) wrapped in `<fieldset>` with `<legend>`.
- [ ] Input types are appropriate (`type="email"`, `type="tel"`, etc.) — affects mobile keyboard and validation.
- [ ] Autocomplete attributes set for common fields (`autocomplete="email"`, `"name"`, `"new-password"`).

## 6. Focus Management

- [ ] On route change in SPAs, focus moves to the new page's heading or main content. Without this, screen reader users and keyboard users get lost.
- [ ] Modals / dialogs trap focus within themselves when open, return focus to the trigger on close.
- [ ] `<dialog>` element or appropriate WAI-ARIA dialog pattern used for modals.
- [ ] No unexpected focus shifts triggered by user typing or scrolling.
- [ ] Skip-link ("Skip to main content") provided on pages with extensive navigation.

## 7. Language and Text

- [ ] `<html lang>` attribute set. Sections in different languages use nested `lang` attributes.
- [ ] Page titles are unique and descriptive per view.
- [ ] Reading order in source matches visual order (don't rely on CSS to reorder for sighted users when screen readers follow source).
- [ ] Text can be resized to 200% without loss of content or functionality.
- [ ] Text reflows at small viewport widths (no required horizontal scroll at 320px).

## 8. Dynamic Content / Live Regions

- [ ] Status updates (toasts, inline save indicators, loading states) announced to screen readers via `role="status"`, `role="alert"`, or `aria-live`.
- [ ] Loading states distinguish "loading" from "empty" and "error" with text, not just spinner.
- [ ] Content that appears on hover is also accessible via focus (keyboard users need it too).
- [ ] Tooltips use the `role="tooltip"` pattern and are keyboard-reachable via focus or a trigger.

## 9. Platform-Specific

### React Native / Mobile
- [ ] `accessibilityLabel`, `accessibilityHint`, `accessibilityRole` set on custom components.
- [ ] Touch targets at least 44×44 pt (iOS) / 48×48 dp (Android).
- [ ] Dynamic Type / font scaling supported — no fixed pixel sizes on text.

### Tamagui / Styled systems
- [ ] Theme tokens include contrast-tested pairs, not just aesthetic pairs.
- [ ] Component library's built-in a11y props used (don't bypass for visual tweaks).

### Godot / Game UI
- [ ] Remappable inputs (keyboard, gamepad, accessibility devices).
- [ ] Subtitles for voice content.
- [ ] Colorblind-accessible palettes (or a colorblind mode).
- [ ] No required-speed interactions for narrative paths.

---

## 10. Tooling (Describe, Don't Auto-Run)

- **axe-core / axe DevTools** — automated a11y scanner, catches ~30–40% of issues.
- **Lighthouse** — Chromium's built-in a11y audit.
- **WAVE** — visual overlay tool.
- **Storybook a11y addon** — per-component checks.
- **eslint-plugin-jsx-a11y** / framework equivalents — static analysis on markup.
- **Pa11y** — CLI scanner good for CI integration.

None of these catch everything. Manual keyboard testing and screen-reader testing remain necessary — and are beyond the scope of an LLM audit.

---

## 11. What a Finding Looks Like

```yaml
id: TD-041
category: accessibility
severity: medium
effort: s
file: apps/mobile/src/screens/Home.tsx
line: 58
evidence: "IconButton at line 58 has no accessibilityLabel; icon prop is 'menu'. Screen readers announce only the icon character."
tags: [react-native, labels, wcag-1-1-1]
auto_fixable: false
risk_if_unfixed: "Screen-reader users cannot identify the control's purpose. Violates WCAG 1.1.1 (Non-text Content)."
```

**Description** — Specific element/component and what's missing.
**Rationale** — Which users are affected, how. Reference WCAG when applicable.
**Suggested fix** — Concrete: "Add `accessibilityLabel=\"Open menu\"`" — not "improve accessibility".

---

## 12. What Is NOT Accessibility Debt

- Visual design preferences ("the button is too small" without a numeric test).
- Absence of theme options that were never planned.
- Browser quirks in obsolete browsers the project doesn't support.
- Framework-default patterns that are conventionally accessible (don't reinvent).
- Issues in third-party embedded content the project can't modify (note them for the product team; they're out of scope for this audit).
