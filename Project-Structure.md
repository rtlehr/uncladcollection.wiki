## Frontend Structure

```text
resources/js/
├── Components/
│   ├── Shared/
│   ├── Blog/
│   ├── Comments/
│   ├── Assets/
│   ├── Orders/
│   ├── Cart/
│   └── Admin/
├── Pages/
│   ├── Blog/
│   ├── Images/
│   ├── Favorites/
│   ├── Purchases/
│   └── Admin/
├── composables/
├── layouts/
├── lib/
├── types/
└── app.ts
```

## Shared Components

Cross-feature UI building blocks belong in:

```text
resources/js/Components/Shared/
```

## Feature Components

Feature-specific components belong in their own folders, such as:

```text
resources/js/Components/Blog/
resources/js/Components/Comments/
resources/js/Components/Assets/
```

## Pages

Inertia pages belong in:

```text
resources/js/Pages/
```

Pages should compose components rather than own every visual detail.

## Types

Shared TypeScript contracts belong in:

```text
resources/js/types/
```

Recommended files:

```text
blog.ts
user.ts
asset.ts
comment.ts
license.ts
order.ts
pagination.ts
```

## Utilities

Pure reusable functions belong in:

```text
resources/js/lib/
```

## Composables

Reusable reactive logic belongs in:

```text
resources/js/composables/
```

## Backend Structure

Follow Laravel conventions and use service classes for substantial workflows such as purchases, Stripe checkout, activity logging, asset processing, collection archive generation, and AI metadata.

## Future Asset Support

Future downloadable asset support may include raster images, EPS vectors, ZIP collection archives, and AI-generated metadata.

Avoid assuming every downloadable asset can be rendered directly in the browser.

A future frontend contract may include:

```ts
interface Asset {
    id: number;
    title: string;
    slug: string;
    asset_type: 'raster' | 'vector' | 'archive';
    preview_url?: string | null;
    thumbnail_url?: string | null;
    download_url?: string | null;
    mime_type?: string | null;
    file_extension?: string | null;
}
```

This does not require an immediate backend migration.

## Documentation

Project documentation belongs in:

```text
docs/
```
