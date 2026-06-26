## Timing Checks

Timing checks block submissions that arrive faster than a person could reasonably complete a form. Increase the minimum time if legitimate visitors are being blocked.

## Token Lifetime

Validation tokens expire automatically after the configured lifetime. The default of 120 minutes is appropriate for most websites.

## Proof of Work

Proof of Work adds an additional computational challenge before a submission is accepted.

Use it when:

- your site receives persistent automated spam
- your website uses HTTPS
- visitors normally have JavaScript enabled

The default complexity provides a good balance between protection and user experience.

## Data Options

You can optionally retain honeypot values for debugging or integration with submission logging plugins. For normal operation this should remain disabled.

## Event Retention

Configure how many blocked events are stored and optionally remove older events automatically.