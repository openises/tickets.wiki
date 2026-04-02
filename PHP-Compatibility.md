# PHP Compatibility

TicketsCAD 3.44.1+ supports **PHP 7.0 through 8.4+** via a built-in compatibility layer.

## Supported Versions

| PHP Version | Status | Notes |
|-------------|--------|-------|
| 8.4 | Supported | Current release, fully tested |
| 8.3 | Supported | Fully tested |
| 8.2 | Supported | Default in Docker image |
| 8.1 | Supported | `strftime()` deprecation suppressed |
| 8.0 | Supported | `each()` and `create_function()` polyfilled |
| 7.4 | Supported | End of life, but works |
| 7.3 | Supported | Minimal testing |
| 7.2 | Supported | Minimal testing |
| 7.0–7.1 | Best effort | May work, not actively tested |

## Compatibility Layer

The file `incs/compat.inc.php` automatically polyfills functions removed in newer PHP versions:

| Function | Removed In | Polyfill |
|----------|-----------|----------|
| `utf8_encode()` / `utf8_decode()` | PHP 8.2 | `mb_convert_encoding()` fallback |
| `each()` | PHP 8.0 | Manual array iteration |
| `create_function()` | PHP 8.0 | `eval()` wrapper |
| `FILTER_SANITIZE_STRING` | PHP 8.1 | Maps to `FILTER_DEFAULT` |
| `str_contains()` / `str_starts_with()` / `str_ends_with()` | Added in 8.0 | Backported for PHP 7.x |

Deprecation warnings from `strftime()`, null parameter passing, and `${var}` interpolation are suppressed.

## Recommended Version

**PHP 8.2** is the recommended version. It's the default in the Docker image and receives active security updates.

## Checking Your PHP Version

```bash
php -v
```

Or visit `http://your-server/tickets/tools/diagnose.php` for a full compatibility check.
