# 📦 Installation

php-calendar requires **PHP 8.3** or newer. It has no runtime dependencies.

```bash
composer require rumenx/php-calendar
```

```php
use Rumenx\Calendar;

$calendar = new Calendar();
```

## 🔒 Text handling

Text values are escaped for RFC 5545. A comma, semicolon, backslash, or newline in a summary, location, or description stays inside that field. Recurrence rules, addresses, and URLs reject control characters instead of being rewritten. `url` and `organizer` are written into the calendar. An email address without a `mailto:` prefix gets one.

Next: [Quick Start](Quick-Start)
