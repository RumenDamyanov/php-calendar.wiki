# ⚡ Quick Start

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

`addEvent()` accepts one event array. `toIcs()` returns the calendar text. Dates use `YYYY-MM-DD HH:MM:SS`.

See [Event Properties](Event-Properties) for every field, and [Examples](Examples) for recurrence and attendees.
