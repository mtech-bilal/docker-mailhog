# MailHog Setup for Laravel

## Quick Start

Start MailHog:
```bash
docker-compose up -d
```

Stop MailHog:
```bash
docker-compose down
```

## Web Interface Access

**URL:** http://localhost:8025

**Credentials:** No authentication required (open access)

Access the web interface to view all captured emails in real-time.

## Laravel Configuration

### Option 1: .env Configuration (Recommended)

Add these settings to your Laravel `.env` file:

```env
MAIL_MAILER=smtp
MAIL_HOST=127.0.0.1
MAIL_PORT=1025
MAIL_USERNAME=null
MAIL_PASSWORD=null
MAIL_ENCRYPTION=null
MAIL_FROM_ADDRESS="noreply@example.com"
MAIL_FROM_NAME="${APP_NAME}"
```

### Option 2: config/mail.php Configuration

If you prefer to configure directly in `config/mail.php`:

```php
'mailers' => [
    'smtp' => [
        'transport' => 'smtp',
        'host' => env('MAIL_HOST', '127.0.0.1'),
        'port' => env('MAIL_PORT', 1025),
        'encryption' => env('MAIL_ENCRYPTION', null),
        'username' => env('MAIL_USERNAME'),
        'password' => env('MAIL_PASSWORD'),
        'timeout' => null,
    ],
],
```

## Connection Details

| Setting | Value |
|---------|-------|
| SMTP Host | `127.0.0.1` or `localhost` |
| SMTP Port | `1025` |
| Username | Not required (leave null) |
| Password | Not required (leave null) |
| Encryption | None (leave null) |
| Web UI URL | http://localhost:8025 |
| Web UI Port | `8025` |

## Testing Email in Laravel

### Artisan Tinker Test
```bash
php artisan tinker
```

Then run:
```php
Mail::raw('Test email from Laravel', function($message) {
    $message->to('test@example.com')
            ->subject('Test Email');
});
```

### Controller Test
```php
use Illuminate\Support\Facades\Mail;
use Illuminate\Mail\Message;

Mail::raw('This is a test email', function (Message $message) {
    $message->to('recipient@example.com')
            ->subject('Test Email from Laravel');
});
```

## Docker Network Note

If your Laravel application is also running in Docker, you need to:

1. Make sure your Laravel container is connected to the `laravel` network
2. Change `MAIL_HOST` to `mailhog` (the service name) instead of `127.0.0.1`

Example for Laravel in Docker:
```env
MAIL_HOST=mailhog
MAIL_PORT=1025
```

## Troubleshooting

### Check if MailHog is running
```bash
docker ps | grep mailhog
```

### View MailHog logs
```bash
docker logs mailhog
```

### Connection refused error
- Make sure MailHog container is running
- Check if port 1025 is not being used by another service
- If Laravel is in Docker, use `mailhog` as hostname instead of `127.0.0.1`

### Emails not appearing in Web UI
- Check Laravel logs: `storage/logs/laravel.log`
- Verify SMTP settings in `.env`
- Clear config cache: `php artisan config:clear`

## Features

- Captures all outgoing emails from your Laravel application
- Web interface to view and inspect emails
- No actual emails are sent (perfect for development/testing)
- Supports viewing HTML and plain text versions
- View email headers and raw MIME content
- Search and filter emails
- Delete individual or all emails
