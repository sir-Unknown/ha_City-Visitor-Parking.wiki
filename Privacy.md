# Privacy

## Logging

The integration should not log credentials or raw license plates.

## Diagnostics

Diagnostics should redact sensitive values.

## Service responses

`list_favorites` and `list_reservations` can return raw license plates in service responses.
Use this output carefully in logs and screenshots.
