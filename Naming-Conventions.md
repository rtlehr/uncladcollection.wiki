## General Rules

- Use descriptive names.
- Prefer domain language over implementation language.
- Avoid abbreviations unless widely understood.
- Keep backend, frontend, route, and database terminology aligned.

## Vue Components

Use PascalCase filenames:

```text
BlogPostCard.vue
UserAvatar.vue
AssetPreview.vue
OrderStatusBadge.vue
```

Use component names that describe the concept rendered, not the HTML structure.

## Shared vs Feature-Specific Naming

Shared components should be generic:

```text
PageHeader.vue
EmptyState.vue
ConfirmActionDialog.vue
```

Feature components should include the domain:

```text
BlogPostCard.vue
CommentStatusBadge.vue
OrderSummary.vue
AssetMetadata.vue
```

## Asset Terminology

Use `Asset` for reusable frontend concepts that may represent JPG, PNG, WebP, EPS, ZIP archives, or future downloadable media.

The backend may continue using existing `Image` models and routes until a broader migration is justified.

Preferred future component names:

```text
AssetCard.vue
AssetPreview.vue
AssetHero.vue
AssetActions.vue
AssetMetadata.vue
```

## Content Terminology

The existing backend may continue using `BlogPost`.

Frontend components should remain flexible enough to display articles, short stories, news, editorials, tutorials, and community updates.

## TypeScript

Use PascalCase for interfaces and type aliases. Use camelCase for variables and functions.

Boolean names should read naturally:

```text
isFeatured
isActive
hasLicense
canDownload
commentsEnabled
commentsVisible
```

## Utilities

Utility filenames should describe the exported behavior:

```text
formatDate.ts
formatCurrency.ts
formatFileSize.ts
contentImages.ts
readingTime.ts
```

## Composables

Use the `use` prefix:

```text
useConfirm.ts
usePermissions.ts
usePagination.ts
useEnhancedContent.ts
```

## Routes

Use predictable REST-style route names where possible.

## Database

- Use snake_case columns.
- Use plural table names.
- Use `_id` suffixes for foreign keys.
- Use `_at` suffixes for timestamps.
- Use `is_` or `has_` prefixes for booleans where appropriate.
