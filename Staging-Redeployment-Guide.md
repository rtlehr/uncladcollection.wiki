This guide explains how to update the Unclad Collection staging server after new application changes have been pushed to the connected Git repository.

## Before You Begin

Confirm that:

- All local changes have been committed and pushed to the branch connected to staging.
- The application works locally.
- Any frontend changes have been built locally with `npm run build`.
- Any new migrations have been reviewed.
- You have access to the Hostinger dashboard and staging terminal or SSH.

Staging site:

```text
https://staging.uncladcollection.com
```

Staging application directory:

```text
/home/u534944418/domains/staging.uncladcollection.com/public_html
```

---

## 1. Open the Hostinger Dashboard

1. Sign in to Hostinger.
2. Open the hosting plan containing `staging.uncladcollection.com`.
3. Open the staging website management page.
4. Navigate to the Git deployment section.
5. Confirm that the correct repository and branch are connected.

## 2. Click Redeploy

1. Click **Redeploy**.
2. Confirm the redeployment when prompted.
3. Wait for Hostinger to finish pulling the latest code.
4. Review the deployment result for errors.

Redeploy normally updates Git-controlled files only. Laravel cleanup, migrations, frontend assets, and permissions may still need attention.

## 3. Open the Staging Terminal

Open Hostinger's browser terminal or connect through SSH.

```bash
cd /home/u534944418/domains/staging.uncladcollection.com/public_html
pwd
```

Expected path:

```text
/home/u534944418/domains/staging.uncladcollection.com/public_html
```

## 4. Confirm the Latest Code

```bash
git status
git log -1 --oneline
```

Confirm the latest commit matches the version pushed from your local computer.

## 5. Put Laravel in Maintenance Mode

```bash
php artisan down
```

## 6. Install PHP Dependencies

```bash
composer install --no-dev --optimize-autoloader
```

If Hostinger blocks Composer scripts because functions such as `proc_open` are disabled, use:

```bash
composer install --no-dev --optimize-autoloader --no-scripts
```

Do not run `composer update` on staging.

## 7. Verify the Staging `.env`

Confirm the file still exists:

```bash
ls -la .env
```

Do not replace the staging `.env` with your local `.env`.

For the AI Asset Assistant, confirm the staging `.env` contains:

```env
AI_ASSET_ASSISTANT_ENABLED=true
AI_ASSET_PROVIDER=ollama
AI_ASSET_FALLBACK_ENABLED=false
AI_ASSET_REQUEST_MAX_EXECUTION_SECONDS=360

OLLAMA_ASSET_BASE_URL=https://ai.uncladcollection.com
OLLAMA_ASSET_API_TOKEN=your-private-token
OLLAMA_ASSET_MODEL=qwen3-vl:8b
OLLAMA_ASSET_NUM_PREDICT=2048
OLLAMA_ASSET_THINK=false
OLLAMA_ASSET_TIMEOUT_SECONDS=300
OLLAMA_ASSET_CONNECT_TIMEOUT_SECONDS=15
```

Never commit the real API token to Git.

## 8. Run Database Migrations

```bash
php artisan migrate --force
```

Do not run `migrate:fresh` on staging because it deletes existing data.

## 9. Clear Laravel Caches

```bash
php artisan optimize:clear
```

Optionally rebuild production caches:

```bash
php artisan config:cache
php artisan route:cache
php artisan view:cache
```

If route caching fails because a route uses a closure, skip `route:cache` until that route is corrected.

## 10. Build the Frontend Locally

The staging server does not currently have Node and npm installed, so build on your Windows development computer.

From the local project folder:

```powershell
npm install
npm run build
```

This creates or updates:

```text
public/build/
```

## 11. Upload the Frontend Build

Upload the entire local `public/build` directory to:

```text
/home/u534944418/domains/staging.uncladcollection.com/public_html/public/build
```

Replace the previous build files.

Verify the manifest exists:

```bash
ls -la public/build
```

You should see:

```text
public/build/manifest.json
```

## 12. Confirm Writable Directories

Laravel must be able to write to:

```text
storage/
bootstrap/cache/
```

Run:

```bash
mkdir -p storage/logs
mkdir -p storage/framework/cache
mkdir -p storage/framework/sessions
mkdir -p storage/framework/views
mkdir -p bootstrap/cache
chmod -R 775 storage bootstrap/cache
```

## 13. Confirm the Storage Link

```bash
ls -la public/storage
```

If the link already exists and works, do nothing.

If it is missing and the server permits symbolic links:

```bash
php artisan storage:link
```

Do not delete a working storage link unnecessarily.

## 14. Confirm Upload Directories

```bash
mkdir -p storage/app/public/branding
mkdir -p storage/app/public/assets
mkdir -p storage/app/public/marketing
chmod -R 775 storage/app/public
```

## 15. Bring the Application Back Online

```bash
php artisan up
```

## 16. Test the Staging Site

Open:

```text
https://staging.uncladcollection.com
```

Check:

1. Public homepage loads.
2. Login page loads.
3. Admin dashboard loads.
4. Assets index loads.
5. Asset edit page loads.
6. Branding images display.
7. Existing uploaded images display.
8. No Vite manifest error appears.
9. No 403 or 500 error appears.

## 17. Test the AI Asset Assistant

1. Open an existing asset in the admin area.
2. Click **Get AI Suggestions** or **Regenerate Suggestions**.
3. Confirm the non-sexual-content statement.
4. Click **Analyze Preview**.
5. Wait for the Qwen3-VL response.
6. Select several fields.
7. Click **Apply Selected**.
8. Confirm the selected values appear immediately in the form.
9. Save or reopen the asset and confirm the values persisted.

## 18. Check Laravel Logs if Something Fails

```bash
tail -n 100 storage/logs/laravel.log
```

To watch the log while reproducing a problem:

```bash
tail -f storage/logs/laravel.log
```

Press `Ctrl+C` to stop watching.

---

# Common Problems

## Vite Manifest Not Found

Cause: `public/build/manifest.json` is missing.

Fix:

1. Run `npm run build` locally.
2. Upload the complete `public/build` directory.
3. Run:

```bash
php artisan optimize:clear
```

## 500 Server Error

```bash
php artisan optimize:clear
tail -n 100 storage/logs/laravel.log
chmod -R 775 storage bootstrap/cache
```

## Database Connection Error

Check the staging `.env` database values. Do not copy local XAMPP credentials to staging.

## AI Request Times Out

Confirm:

```env
AI_ASSET_REQUEST_MAX_EXECUTION_SECONDS=360
OLLAMA_ASSET_TIMEOUT_SECONDS=300
OLLAMA_ASSET_CONNECT_TIMEOUT_SECONDS=15
```

Then run:

```bash
php artisan optimize:clear
```

Also confirm Hostinger's PHP execution limit is at least 360 seconds.

## AI Request Returns cURL 56 or SSL EOF

Confirm the latest streamed Ollama provider hotfix is deployed, then run:

```bash
php artisan optimize:clear
```

Retry once after the model has warmed up.

## Storage Images Do Not Display

```bash
ls -la public/storage
ls -la storage/app/public
```

Confirm the storage link is correct and files are readable.

---

# Recommended Command Sequence

After clicking **Redeploy**, the usual terminal sequence is:

```bash
cd /home/u534944418/domains/staging.uncladcollection.com/public_html

php artisan down
composer install --no-dev --optimize-autoloader
php artisan migrate --force
php artisan optimize:clear
chmod -R 775 storage bootstrap/cache
php artisan up
```

Then upload the locally built:

```text
public/build/
```

Finally, test the public site, admin area, asset editing, uploads, and AI Asset Assistant.

---

# Post-Deployment Checklist

- [ ] Redeploy completed successfully
- [ ] Correct Git commit is on staging
- [ ] Composer dependencies installed
- [ ] Staging `.env` preserved
- [ ] Database migrations completed
- [ ] Laravel caches cleared
- [ ] Frontend build uploaded
- [ ] `public/build/manifest.json` exists
- [ ] Storage directories are writable
- [ ] Storage link works
- [ ] Branding images display
- [ ] Public site loads
- [ ] Admin dashboard loads
- [ ] Asset pages load
- [ ] AI suggestions generate
- [ ] Apply Selected updates visible form fields
- [ ] No new Laravel log errors
