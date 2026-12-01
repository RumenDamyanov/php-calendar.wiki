# php-calendar

Generate an RFC 5545 calendar file from PHP 8.3 or newer. The public API is `addEvent()` and `toIcs()`. Text is escaped for ICS. `url` and `organizer` are written into the calendar. An email address without a `mailto:` prefix gets one.

```php
use Rumenx\Calendar;

$calendar = new Calendar();
$calendar->addEvent([
    'summary' => 'Team Meeting',
    'start' => '2025-08-15 10:00:00',
    'end' => '2025-08-15 11:00:00',
    'location' => 'Conference Room',
    'description' => 'Weekly team sync meeting',
]);

file_put_contents('meeting.ics', $calendar->toIcs());
```

The package README has the event fields and the Laravel and Symfony examples: <https://github.com/RumenDamyanov/php-calendar>
