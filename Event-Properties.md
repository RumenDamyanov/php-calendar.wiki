# 📋 Event Properties

`addEvent()` accepts these keys:

| Field | Required | Purpose |
| --- | --- | --- |
| `summary` | yes | Event title |
| `start` | yes | Start, `YYYY-MM-DD HH:MM:SS` |
| `end` | yes | End, `YYYY-MM-DD HH:MM:SS` |
| `location` | no | Where the event happens |
| `description` | no | Longer text |
| `rrule` | no | Recurrence rule in RFC 5545 form |
| `attendees` | no | List of email addresses |
| `organizer` | no | Organizer email address |
| `alarm` | no | Reminder, with `trigger` and `description` |
| `url` | no | Event URL |

Text fields are escaped. `rrule`, addresses, and URLs reject control characters. An organizer or attendee address without a `mailto:` prefix gets one.

```php
$calendar->addEvent([
    'summary' => 'Doctor Appointment',
    'start' => '2025-08-25 14:30:00',
    'end' => '2025-08-25 15:00:00',
    'alarm' => [
        'trigger' => '-PT30M',
        'description' => 'Appointment reminder',
    ],
]);
```
