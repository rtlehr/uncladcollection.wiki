## Prerequisites

-   PHP 8.4+
-   Composer
-   Node.js LTS
-   MySQL
-   Stripe CLI (for payment testing)

## Start the Application

Open three terminal windows in the project root.

### Terminal 1 - Laravel Server

``` powershell
php artisan serve
```

Application URL:

``` text
http://127.0.0.1:8000
```

### Terminal 2 - Vite Development Server

``` powershell
npm run dev
```

### Terminal 3 - Stripe Webhook Listener (Only Required When Testing Purchases)

``` powershell
stripe listen --all-snapshot --forward-to http://127.0.0.1:8000/stripe/webhook
```

If the webhook secret changes, update:

``` env
STRIPE_WEBHOOK_SECRET=whsec_xxxxxxxxx
```

Then run:

``` powershell
php artisan optimize:clear
```

## Common Commands

### Clear Laravel Cache

``` powershell
php artisan optimize:clear
```

### Run Migrations

``` powershell
php artisan migrate
```

### Rebuild Database

``` powershell
php artisan migrate:fresh --seed
```

## Testing Stripe Purchases

1.  Start Laravel Server
2.  Start Vite
3.  Start Stripe Listener
4.  Log in to the application
5.  Purchase an image

Test Card:

``` text
4242 4242 4242 4242
Any future expiration date
Any CVC
Any ZIP code
```

## Notes

-   The Stripe listener is only required during local development.
-   Production environments receive webhooks directly from Stripe and do
    not require the Stripe CLI.
