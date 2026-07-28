# Unclad Collection — Production Readiness Checkpoint

Use this checklist after completing Epic 6 and before starting the next Epic.

---

## 1. Source Control and Release Preparation

- [ ] Confirm the latest Epic 6 code is committed.
- [ ] Confirm all hotfixes are included in the main branch.
- [ ] Confirm no local-only files are required for the application to run.
- [ ] Review `git status` and confirm the working tree is clean.
- [ ] Create a release tag or checkpoint branch for the completed Epic 6 state.
- [ ] Confirm `.env`, `.env.testing`, credentials, and secrets are not committed.
- [ ] Confirm the staging server is running the exact intended commit.
- [ ] Record the deployed commit hash in the release notes.
- [ ] Back up the staging database before final validation.

---

## 2. Dependency and Build Validation

### PHP

- [ ] Run:

```bash
composer install
composer validate
composer audit
```

- [ ] Confirm PHP 8.4 is active.
- [ ] Confirm required PHP extensions are enabled.
- [ ] Confirm the ZIP extension is enabled for package downloads.
- [ ] Confirm Composer completes without dependency conflicts.

### Node and Vite

- [ ] Run:

```bash
npm install
npm audit
npm run build
```

- [ ] Confirm the production build completes successfully.
- [ ] Review warnings and confirm none indicate a broken import or duplicated module.
- [ ] Confirm `public/build/manifest.json` exists.
- [ ] Confirm generated Wayfinder routes are current.

### Laravel caches

- [ ] Run:

```bash
php artisan optimize:clear
php artisan config:cache
php artisan route:cache
php artisan view:cache
```

- [ ] Confirm the application still loads after caches are generated.
- [ ] Run `php artisan optimize:clear` again before debugging any cache-related issue.

---

## 3. Database and Migration Validation

- [ ] Confirm the development and testing databases are separate.
- [ ] Confirm `.env.testing` and `phpunit.xml` point to the testing database.
- [ ] Run migration status:

```bash
php artisan migrate:status
```

- [ ] Confirm every migration shows as completed.
- [ ] Rebuild the testing database:

```bash
php artisan migrate:fresh --env=testing
```

- [ ] Run a staging database rebuild only when the environment contains disposable data:

```bash
php artisan migrate:fresh --seed --force
```

- [ ] Confirm all required seeders ran.
- [ ] Confirm permissions, roles, users, license types, assets, help content, public pages, and demo notifications exist.
- [ ] Confirm `CustomerNotificationDemoSeeder` is registered in `DatabaseSeeder` when demo notifications are desired.
- [ ] Confirm no migration causes data loss on an existing populated database.
- [ ] Test a normal incremental migration against a backup copy of production-like data.

---

## 4. Complete Automated Test Suite

- [ ] Run the complete test suite:

```bash
php artisan test
```

- [ ] Confirm all tests pass.
- [ ] Record the final number of passing tests.
- [ ] Confirm there are no skipped tests that should be active.
- [ ] Confirm test execution uses the testing database.

### Epic 6 regression tests

- [ ] Customer account tests pass.
- [ ] Wish-list tests pass.
- [ ] Unified download tests pass.
- [ ] License Center tests pass.
- [ ] Notification Center tests pass.
- [ ] Discovery notification tests pass.
- [ ] Order and privacy tests pass.
- [ ] Retention analytics tests pass.
- [ ] Customer Experience Operations tests pass.

Suggested commands:

```bash
php artisan test --filter=WishListTest
php artisan test --filter=UnifiedDownloadTest
php artisan test --filter=LicenseCenterTest
php artisan test --filter=NotificationCenterTest
php artisan test --filter=CustomerDiscoveryNotificationTest
php artisan test --filter=OrderPrivacyTest
php artisan test --filter=CustomerRetentionAnalyticsTest
php artisan test --filter=CustomerExperienceOperationsTest
```

---

## 5. Staging Deployment Validation

- [ ] Confirm staging uses the intended PHP version.
- [ ] Confirm the staging `.env` values are correct.
- [ ] Confirm `APP_ENV=staging` or the intended environment name.
- [ ] Confirm `APP_DEBUG=false`.
- [ ] Confirm `APP_URL` uses the staging domain and HTTPS.
- [ ] Confirm storage links exist:

```bash
php artisan storage:link
```

- [ ] Confirm writable permissions for:

```text
storage/
bootstrap/cache/
```

- [ ] Confirm migrations completed.
- [ ] Confirm seed data appears correctly.
- [ ] Confirm the public homepage loads.
- [ ] Confirm `/account` loads for customers.
- [ ] Confirm `/admin` loads only for authorized staff.
- [ ] Confirm ordinary customers cannot access internal administration pages.
- [ ] Confirm old customer URLs redirect correctly.
- [ ] Confirm asset images, thumbnails, videos, and downloads resolve correctly.
- [ ] Confirm the public header order is correct:
  - Cart
  - Administration, when authorized
  - My Account
  - Notification bell
  - Help icon at the far right
- [ ] Confirm My Tickets uses the public account layout.
- [ ] Confirm admin support pages still use the admin layout.

---

## 6. Queue Worker Verification

- [ ] Confirm the queue connection is configured correctly.
- [ ] Confirm queued jobs are not unintentionally using `sync` on staging or production.
- [ ] Start the queue worker:

```bash
php artisan queue:work --tries=3
```

- [ ] Confirm the worker remains active after closing the terminal.
- [ ] Configure Supervisor, systemd, or the hosting control panel to keep the worker running.
- [ ] Confirm the worker restarts automatically after deployment.
- [ ] Confirm failed jobs are recorded.
- [ ] Review failed jobs:

```bash
php artisan queue:failed
```

- [ ] Retry a failed job in staging.
- [ ] Confirm notification emails are queued.
- [ ] Confirm in-app notifications still appear when email delivery fails.
- [ ] Confirm large jobs do not exceed worker timeout or memory limits.
- [ ] Confirm package-download jobs, when used, can complete successfully.
- [ ] Confirm temporary files are cleaned up after package generation.

---

## 7. Scheduler Verification

- [ ] Confirm `routes/console.php` or scheduled task registration contains the intended commands.
- [ ] Review scheduled commands:

```bash
php artisan schedule:list
```

- [ ] Confirm the system cron runs Laravel every minute:

```cron
* * * * * cd /path/to/uncladcollection && php artisan schedule:run >> /dev/null 2>&1
```

- [ ] Confirm the cron uses the correct PHP executable.
- [ ] Confirm the scheduler is running in the correct project directory.
- [ ] Confirm discovery notifications run at the intended cadence.
- [ ] Confirm customer-experience maintenance runs at the intended cadence.
- [ ] Confirm temporary ZIP cleanup runs.
- [ ] Confirm stale notification-watch cleanup runs.
- [ ] Confirm commands use overlap protection where appropriate.
- [ ] Confirm commands do not run twice from multiple cron entries.
- [ ] Review scheduler output and Laravel logs after a scheduled run.

Suggested manual checks:

```bash
php artisan customer-notifications:send --dry-run
php artisan customer-experience:maintain --dry-run
```

---

## 8. Email Delivery Testing

- [ ] Confirm the production email provider is configured.
- [ ] Confirm sender name and sender address are correct.
- [ ] Confirm the application can send to an external test address.
- [ ] Confirm email verification works.
- [ ] Confirm password reset email works.
- [ ] Confirm support-ticket emails work.
- [ ] Confirm order-status emails work.
- [ ] Confirm fulfillment emails work.
- [ ] Confirm license-status emails work.
- [ ] Confirm discovery emails obey customer preferences.
- [ ] Confirm required transactional messages cannot be disabled incorrectly.
- [ ] Confirm optional marketing or discovery messages can be disabled.
- [ ] Confirm email links use the correct HTTPS staging or production domain.
- [ ] Confirm emails do not expose private data in the subject line.
- [ ] Confirm email failures appear in the failed-job workflow.
- [ ] Confirm SPF, DKIM, and DMARC are configured for the sending domain.
- [ ] Check messages in Gmail, Outlook, and a mobile mail client.
- [ ] Confirm email formatting remains readable with images blocked.

---

## 9. Public Customer Experience Review

### Account

- [ ] Customer login redirects to `/account`.
- [ ] Customer registration redirects to `/account`.
- [ ] Admin login redirects appropriately.
- [ ] Account navigation works on desktop and mobile.
- [ ] Overview cards show accurate counts.
- [ ] Recently viewed items appear correctly.
- [ ] Recommendations honor privacy settings.

### Wish lists

- [ ] Existing favorites appear in the default Favorites list.
- [ ] Named wish lists can be created, renamed, and deleted.
- [ ] The default Favorites list cannot be deleted.
- [ ] Assets can be added to multiple lists.
- [ ] Favorite counts are not inflated by multiple lists.
- [ ] Private lists are not publicly accessible.
- [ ] Unlisted links work.
- [ ] Disabling sharing invalidates old share links.
- [ ] Wish-list notification settings work.

### Orders and licenses

- [ ] Order history loads.
- [ ] Order detail pages show the correct customer only.
- [ ] Payment and fulfillment statuses are accurate.
- [ ] Tracking details display correctly.
- [ ] Active licenses display correctly.
- [ ] Expiring licenses display warnings.
- [ ] Expired licenses remain visible but block downloads.
- [ ] Revoked licenses remain visible and explain restrictions.
- [ ] Refunded licenses remain visible and explain status.
- [ ] License certificates download correctly.
- [ ] Proof-of-purchase documents download correctly.
- [ ] PDF contents use purchase-time snapshots.

### Downloads

- [ ] Individual Asset files download.
- [ ] Download All creates a valid ZIP.
- [ ] Legacy image downloads still work.
- [ ] Download limits are enforced.
- [ ] Expired or revoked licenses cannot download.
- [ ] A customer cannot download another customer’s files.
- [ ] Download history is recorded accurately.
- [ ] Missing files show a useful error.
- [ ] ZIP filenames and file paths are safe.
- [ ] Large downloads complete without exhausting memory.

### Notifications

- [ ] Notification bell displays the correct unread count.
- [ ] Notification inbox loads.
- [ ] Read and unread behavior works.
- [ ] Mark all read works.
- [ ] Notification links open the intended destination.
- [ ] Preference controls save correctly.
- [ ] Price-change alerts respect thresholds.
- [ ] Availability alerts are deduplicated.
- [ ] Collection-placement alerts are deduplicated.
- [ ] Interest notifications use customer affinities.
- [ ] Disabled categories do not generate optional email.
- [ ] Demo notification seed data is removed or disabled before production unless intentionally retained.

### Support tickets

- [ ] My Tickets appears beneath Security.
- [ ] Ticket list uses the public account layout.
- [ ] Ticket detail uses the public account layout.
- [ ] Customers see only their own tickets.
- [ ] Admin support pages remain internal.
- [ ] Ticket attachments can be downloaded safely.

---

## 10. Administrative Experience Review

- [ ] Admin navigation contains only internal functions.
- [ ] Customer-only links are not mixed into the admin sidebar.
- [ ] Admin Command Center finds the new Epic 6 pages.
- [ ] License administration works.
- [ ] License status changes require the correct permission.
- [ ] License status reasons are recorded.
- [ ] Download limits can be adjusted safely.
- [ ] Download resets are audited.
- [ ] Customer Experience Operations page loads.
- [ ] Retention analytics page loads.
- [ ] Retention metrics match direct database checks.
- [ ] Notification operations are visible.
- [ ] Wish-list sharing investigations do not expose unnecessary personal data.
- [ ] Maintenance preview is non-destructive.
- [ ] Maintenance execution removes only intended stale records and temporary files.
- [ ] Admin activity logs capture sensitive changes.

---

## 11. Security Review

- [ ] `APP_DEBUG=false` outside local development.
- [ ] No credentials or secrets are committed.
- [ ] HTTPS is enforced.
- [ ] Secure cookies are enabled.
- [ ] Session domain and same-site settings are correct.
- [ ] CSRF protection is active.
- [ ] Customer routes require authentication and verification where intended.
- [ ] Admin routes require explicit permissions.
- [ ] Route-model binding does not allow cross-customer access.
- [ ] Download authorization checks ownership, license status, and file entitlement.
- [ ] Shared wish-list tokens are non-guessable.
- [ ] Revoked share links stop working.
- [ ] Uploaded filenames cannot cause path traversal.
- [ ] Generated ZIP contents cannot escape the archive directory.
- [ ] PDF documents do not expose internal notes or sensitive payment data.
- [ ] Notification content does not expose private information to the wrong user.
- [ ] Rate limits are active on login, downloads, favorites, wish lists, and notifications.
- [ ] Disabled users cannot access protected areas.
- [ ] Password reset and email verification flows are tested.
- [ ] Security headers are present.
- [ ] Production logs do not contain passwords, tokens, full card data, or secrets.

---

## 12. Privacy Review

- [ ] Privacy preferences save correctly.
- [ ] Personalized recommendations can be disabled.
- [ ] Recently viewed tracking can be disabled.
- [ ] Unlisted sharing can be disabled.
- [ ] Disabling sharing revokes existing public links.
- [ ] Account deletion behavior is documented.
- [ ] Required order and financial records are retained appropriately.
- [ ] Personal information is not shown on shared wish-list pages.
- [ ] Notification preferences distinguish transactional and optional messages.
- [ ] Analytics avoid storing unnecessary sensitive information.
- [ ] IP addresses and user agents have a documented retention policy.
- [ ] Staging does not contain real customer data unless properly protected.

---

## 13. Accessibility Review

Target: WCAG 2.1 AA or better.

### Keyboard

- [ ] Every interactive control is reachable by keyboard.
- [ ] Focus order is logical.
- [ ] Focus remains visible.
- [ ] Dialogs trap focus correctly.
- [ ] Focus returns to the triggering element after a dialog closes.
- [ ] Menus can be opened and closed by keyboard.
- [ ] Wish-list controls do not require a mouse.
- [ ] Notification actions are keyboard accessible.

### Screen readers

- [ ] Pages use one clear `h1`.
- [ ] Heading levels are logical.
- [ ] Buttons have accessible names.
- [ ] Icon-only buttons include `aria-label`.
- [ ] Help and notification icons have clear labels.
- [ ] Statuses are announced with text, not color alone.
- [ ] Unread notifications have meaningful semantics.
- [ ] Save/remove actions provide live feedback.
- [ ] Tables have headers and captions where appropriate.
- [ ] Order timelines are understandable without visual lines.
- [ ] Form validation errors are associated with fields.
- [ ] Images have appropriate alternative text.

### Visual accessibility

- [ ] Text contrast meets AA requirements.
- [ ] Focus contrast is visible in light and dark themes.
- [ ] Controls remain usable at 200% zoom.
- [ ] Pages remain functional at 400% zoom where practical.
- [ ] No information depends only on color.
- [ ] Reduced-motion preferences are respected.
- [ ] Content does not overflow horizontally at common mobile widths.

### Suggested tools

- [ ] Lighthouse accessibility audit
- [ ] axe DevTools
- [ ] WAVE
- [ ] Browser keyboard-only review
- [ ] NVDA on Windows
- [ ] VoiceOver on iPhone or macOS

---

## 14. Mobile Usability Review

Test at minimum:

- [ ] 320 px width
- [ ] 375 px width
- [ ] 390 px width
- [ ] 768 px width
- [ ] Landscape mobile orientation

Review:

- [ ] Public navigation
- [ ] Account navigation
- [ ] Notification bell and Help icon
- [ ] Wish-list dialogs
- [ ] Asset cards
- [ ] Order lists
- [ ] License cards
- [ ] Download controls
- [ ] Notification inbox
- [ ] Preference forms
- [ ] Ticket pages
- [ ] Admin pages on tablet
- [ ] Long filenames and license keys
- [ ] Tables converted to cards or horizontal scroll where appropriate
- [ ] Touch targets are at least approximately 44 by 44 pixels
- [ ] No important action is hover-only
- [ ] Sticky elements do not cover content
- [ ] Browser back behavior is predictable

---

## 15. Performance Review

- [ ] Run Laravel Debugbar or query logging in staging only.
- [ ] Review `/account` for N+1 queries.
- [ ] Review `/account/orders`.
- [ ] Review `/account/library`.
- [ ] Review `/account/notifications`.
- [ ] Review wish-list pages.
- [ ] Review admin retention analytics.
- [ ] Confirm dashboard sections have sensible limits.
- [ ] Confirm discovery sections use caching.
- [ ] Confirm commerce and license status remain current.
- [ ] Confirm database indexes are used for common filters.
- [ ] Confirm unread notification counts are efficient.
- [ ] Confirm retention analytics do not time out with production-sized data.
- [ ] Confirm large ZIP generation does not block normal requests excessively.
- [ ] Confirm temporary ZIP packages are cleaned up.
- [ ] Confirm images use appropriate thumbnail sizes.
- [ ] Confirm lazy loading works.
- [ ] Confirm Vite assets are compressed and cached.
- [ ] Run Lighthouse performance testing.
- [ ] Review server memory and CPU while generating downloads.
- [ ] Review slow query logs.

---

## 16. Logging and Monitoring

- [ ] Confirm Laravel logs are writable.
- [ ] Confirm production log level is appropriate.
- [ ] Confirm exceptions are not displayed to users.
- [ ] Confirm failed queue jobs are monitored.
- [ ] Confirm scheduler failures are visible.
- [ ] Confirm mail failures are logged.
- [ ] Confirm payment webhook failures are logged.
- [ ] Confirm download failures are logged without exposing file paths to users.
- [ ] Confirm disk-space monitoring is active.
- [ ] Confirm database backup monitoring is active.
- [ ] Confirm uptime monitoring is active for:
  - Public homepage
  - Login
  - `/account`
  - `/admin`
  - AI service endpoint, if applicable
- [ ] Confirm error-reporting or alerting is configured.
- [ ] Document where administrators should check when a feature fails.

---

## 17. Backup and Recovery

- [ ] Confirm automated database backups run.
- [ ] Confirm asset files are backed up.
- [ ] Confirm generated thumbnails and derivatives can be rebuilt or are backed up.
- [ ] Confirm environment configuration is securely backed up.
- [ ] Confirm encryption keys are securely retained.
- [ ] Test restoring a database backup to a separate database.
- [ ] Test restoring one Asset and its files.
- [ ] Document rollback steps for a failed deployment.
- [ ] Document how to enter and exit maintenance mode:

```bash
php artisan down
php artisan up
```

- [ ] Confirm a previous build can be redeployed quickly.
- [ ] Confirm migration rollback limitations are documented.

---

## 18. Final Production-Go Decision

### Required before approval

- [ ] Complete test suite passes.
- [ ] Production build passes.
- [ ] Staging deployment matches the intended release.
- [ ] Migrations succeed against production-like data.
- [ ] Queue worker is persistent.
- [ ] Scheduler is active.
- [ ] Email delivery works.
- [ ] Customer account flows work.
- [ ] Orders, licenses, and downloads work.
- [ ] Notifications work.
- [ ] Support tickets use the correct layouts.
- [ ] Admin controls work.
- [ ] Accessibility review has no critical failures.
- [ ] Mobile review has no blocking failures.
- [ ] Security review has no critical findings.
- [ ] Backup and rollback procedures are confirmed.

### Sign-off

- [ ] Application owner approval
- [ ] Technical review complete
- [ ] Staging acceptance complete
- [ ] Release notes complete
- [ ] Deployment date selected
- [ ] Post-deployment monitoring window selected

---

## 19. Post-Deployment Verification

Immediately after deployment:

- [ ] Confirm homepage loads.
- [ ] Confirm login works.
- [ ] Confirm customer redirect goes to `/account`.
- [ ] Confirm admin access goes to `/admin`.
- [ ] Confirm one Asset page loads.
- [ ] Confirm one test purchase flow or Stripe test-mode flow.
- [ ] Confirm webhook processing.
- [ ] Confirm one license appears.
- [ ] Confirm one individual download.
- [ ] Confirm one ZIP download.
- [ ] Confirm one in-app notification.
- [ ] Confirm one queued email.
- [ ] Confirm one scheduled command.
- [ ] Confirm one support ticket submission.
- [ ] Confirm logs contain no new critical errors.
- [ ] Confirm queue has no unexpected failed jobs.
- [ ] Confirm server disk, CPU, and memory are normal.

After 24 hours:

- [ ] Review application logs.
- [ ] Review failed jobs.
- [ ] Review email delivery.
- [ ] Review scheduler execution.
- [ ] Review disk usage from generated packages.
- [ ] Review database performance.
- [ ] Review customer support reports.
- [ ] Record any hotfixes required.

---

## Completion Record

**Release / Commit:** ______________________________________

**Staging URL:** ___________________________________________

**Date started:** __________________________________________

**Date completed:** ________________________________________

**Final test result:** ______________________________________

**Reviewed by:** ___________________________________________

**Approved by:** ___________________________________________

**Notes:**

______________________________________________________________________

______________________________________________________________________

______________________________________________________________________
