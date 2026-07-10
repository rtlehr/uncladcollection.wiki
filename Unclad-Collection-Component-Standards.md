## Purpose

This document defines how Vue components should be designed, organized, and reused throughout Unclad Collection.

## Core Principles

1. Prefer composition over large page components.
2. Extract repeated visual patterns into reusable components.
3. Keep shared components generic.
4. Keep feature-specific components inside their feature folder.
5. Avoid creating abstractions before a real reuse case exists.
6. Immediately use extracted components after creating them.
7. Preserve existing behavior during refactors.

## Component Categories

### Shared Components

Location:

```text
resources/js/Components/Shared/
```

Use for components that can appear across multiple modules.

Examples:

```text
EmptyState.vue
PageHeader.vue
SectionHeader.vue
SidebarCard.vue
UserAvatar.vue
```

Shared components should not depend on blog-, image-, order-, or comment-specific business logic.

### Feature Components

Location:

```text
resources/js/Components/{Feature}/
```

Examples:

```text
resources/js/Components/Blog/
resources/js/Components/Comments/
resources/js/Components/Assets/
resources/js/Components/Orders/
```

Feature components may depend on feature-specific types and utilities.

## Prop Design

- Use typed props.
- Prefer explicit prop names.
- Use nullable types where backend data may be missing.
- Use `withDefaults()` for optional props with defaults.
- Avoid passing entire page props objects when a smaller contract is sufficient.

## Events

- Use clear event names.
- Use `update:modelValue` or `update:{prop}` for two-way bindings.
- Emit domain actions such as `save`, `delete`, `confirm`, or `reset`.

## Slots

Use slots when the parent needs layout control without duplicating component structure.

Common slot names:

```text
default
before
after
actions
icon
footer
```

## Styling

- Use Tailwind utility classes.
- Prefer existing shadcn-vue components where available.
- Keep spacing, border radius, shadow, and typography consistent.
- Preserve dark-mode compatibility.
- Keep mobile layouts functional before enhancing larger breakpoints.

## Accessibility

Every reusable component should consider keyboard navigation, focus states, semantic HTML, accessible labels, alt text, and disabled states.

## Component Size

Review a component for extraction when it repeats, mixes unrelated concerns, or contains reusable visual patterns. Do not split a component merely to reduce line count.

## Page Responsibilities

Pages should receive Inertia props, coordinate page-level state, compose reusable components, and trigger navigation or server requests.

Pages should avoid repeating formatting helpers, card layouts, status styles, and TypeScript interfaces.

## Current Shared Foundation

```text
resources/js/Components/Shared/
├── EmptyState.vue
├── PageHeader.vue
├── SectionHeader.vue
├── SidebarCard.vue
└── UserAvatar.vue
```

## Current Blog Components

```text
resources/js/Components/Blog/
├── BlogAuthorCard.vue
├── BlogMeta.vue
├── BlogPostCard.vue
└── BlogPostList.vue
```
