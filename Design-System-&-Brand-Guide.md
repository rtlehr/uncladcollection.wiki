**Project:** Unclad Collection  
**Phase:** Public Site Polish  
**Status:** Planned

---

# Purpose

This document defines the visual language, interaction patterns, and reusable design standards for Unclad Collection. Every public-facing page should follow these guidelines to ensure a consistent, premium experience.

Goals:

- Consistent branding
- Professional stock photography aesthetic
- Mobile-first responsive design
- Accessible interfaces (WCAG 2.2 AA)
- Reusable Vue components
- Clean, modern UI

---

# Brand Personality

Unclad Collection should feel:

- Natural
- Calm
- Trustworthy
- Premium
- Modern
- Welcoming
- Artistic
- Family-friendly

Avoid visual clutter or overly "techy" styling.

---

# Color Palette

## Primary

- Deep Ocean Blue
- Warm Sand
- Sunset Orange (accent)

## Neutral

- Background
- Surface
- Border
- Muted text
- Primary text

Use accent colors sparingly for calls-to-action.

---

# Typography

## Font Pairing

### Headings
Elegant serif

### Body
Modern sans-serif

## Scale

- H1
- H2
- H3
- H4
- Body
- Small
- Caption

Maintain consistent spacing.

---

# Layout

## Max Width

1280–1440px

## Standard Page Padding

Desktop:
48px

Tablet:
32px

Mobile:
16–20px

---

# Spacing Scale

4
8
12
16
24
32
48
64

Never invent arbitrary spacing.

---

# Cards

Standard card:

- Rounded corners
- Light border
- Soft shadow
- Hover elevation
- Consistent padding

Used for:

- Images
- Blog posts
- Collections
- Authors
- Dashboard widgets

---

# Buttons

Primary

- Filled
- Main CTA

Secondary

- Outline

Ghost

- Low emphasis

Destructive

- Delete only

Icon Buttons

- Square
- Accessible labels

---

# Forms

Inputs should include:

- Label
- Placeholder
- Help text
- Error message

Spacing remains consistent.

---

# Tables

Admin tables use:

- Sortable headers
- Hover states
- Consistent row height
- Empty state component
- Pagination component

---

# Icons

Use Lucide icons only.

Keep icon sizes consistent.

Do not mix icon libraries.

---

# Images

Landscape:
16:9

Hero:
21:9

Thumbnail:
1:1

Author:
1:1

Avoid stretching.

---

# Public Image Cards

Every image card should support:

- Favorite
- License indicator
- Photographer
- Title
- Hover animation

---

# Page Structure

Each public page follows:

1. Hero
2. Main Content
3. Supporting Sections
4. CTA
5. Footer

---

# Motion

Use subtle animations:

- 150–250ms
- Fade
- Scale
- Slide

Avoid distracting movement.

---

# Accessibility

All pages must provide:

- Keyboard navigation
- Focus indicators
- ARIA labels
- Color contrast
- Screen-reader friendly controls

---

# Responsive Design

Support:

- Mobile
- Tablet
- Desktop
- Large desktop

Never hide essential functionality on mobile.

---

# Component Standards

Reusable components should be preferred over duplicated markup.

Examples:

- PageHeader
- SectionHeader
- SidebarCard
- StatusBadge
- EmptyState
- Pagination
- ConfirmActionDialog
- FilterToolbar
- SearchToolbar
- ActionToolbar

---

# Photography Style

Images should emphasize:

- Natural lighting
- Authentic moments
- Outdoor environments
- Respectful presentation
- High technical quality

---

# Performance

Target:

- Lighthouse 90+
- Fast image loading
- Lazy loading
- Minimal layout shift

---

# Design Principles

Every UI decision should prioritize:

1. Simplicity
2. Consistency
3. Readability
4. Accessibility
5. Performance
6. Professional polish

---

# Implementation Order

- UC-P001 Landing Page
- UC-P002 Image Detail
- UC-P003 Search Experience
- UC-P004 Homepage Sections
- UC-P005 Photographer Pages
- UC-P006 Collection Pages
- UC-P007 Blog Experience
- UC-P008 Mobile UX
- UC-P009 Micro Animations
- UC-P010 SEO
- UC-P011 Social Sharing
- UC-P012 Empty States
- UC-P013 Member Dashboard
- UC-P014 Notifications
- UC-P015 Brand Polish

---

This guide becomes the visual standard for every future public-facing feature.
