## Development Priorities

1. Preserve working behavior.
2. Prefer small, testable refactors.
3. Reuse existing components and utilities.
4. Keep authorization enforced server-side.
5. Keep frontend permission checks focused on visibility and user experience.
6. Avoid premature abstraction.
7. Document architectural decisions that affect future development.

## Refactor Workflow

1. Identify duplication or mixed responsibilities.
2. Define the reusable concept.
3. Create the shared type, utility, composable, or component.
4. Replace the original implementation immediately.
5. Test the affected page.
6. Remove unused imports and dead code.
7. Move to the next small extraction.

## TypeScript

- Avoid `any` unless necessary.
- Create shared interfaces for repeated backend payloads.
- Use explicit nullability.
- Add a reusable pagination type instead of repeating paginator shapes.

## Vue

- Use `<script setup lang="ts">`.
- Prefer computed properties over duplicated template expressions.
- Keep DOM transformation logic out of templates.
- Move large reusable reactive workflows into composables.
- Use named slots for flexible reusable layouts.

## Laravel

- Use Form Request classes for substantial validation.
- Use policies or permission middleware for authorization.
- Continue using Laravel Gate integration with the custom permission system.
- Use eager loading to prevent N+1 queries.
- Keep controllers focused on request coordination.
- Use services for payment, downloads, archives, image processing, and AI metadata workflows.

## Authorization

The custom permission system is connected to Laravel Gate. Use Laravel-native `can()` checks and permission middleware. Avoid direct role-name checks unless the role itself is the explicit business rule.

## File Uploads

Future upload support may include raster images, EPS vectors, and archives.

Validation should consider MIME type, extension, file size, dimensions where applicable, archive contents, safe filenames, and protected storage.

EPS files should use generated raster previews rather than direct browser rendering.

ZIP collection downloads should be generated asynchronously or cached if on-demand generation becomes expensive.

## AI Metadata

Future AI assistance may suggest descriptions, keywords, categories, and accessibility alt text.

AI output should remain a suggestion until reviewed. Do not overwrite manually edited metadata without confirmation.

Potential provenance fields:

```text
ai_generated
ai_provider
ai_model
ai_generated_at
ai_reviewed_at
ai_reviewed_by
```

## Content Types

The blog system may also support short stories and other written content. Avoid assumptions that every post is a traditional article.

Potential future fields:

```text
content_type
subtitle
series_id
chapter_number
estimated_reading_time
```

Do not add these until a concrete requirement exists.

## Testing

At minimum, test public rendering, authenticated actions, permissions, validation failures, file uploads, purchase/download authorization, empty states, mobile layouts, and dark mode where supported.

## Code Cleanup

Before committing:

```text
Remove console.log
Remove dd and dump
Remove unused imports
Remove dead props
Remove commented-out code
Run formatter
Run TypeScript checks
Run tests
```

## Git Commits

Prefer focused commits such as:

```text
refactor(blog): extract reusable blog post card
refactor(shared): add reusable page header
fix(blog): use tag count for tags sidebar
docs: add component and naming standards
```
