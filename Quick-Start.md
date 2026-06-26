1. Open **Contact → Simple Honeypot**.
2. Review the default settings.
3. Edit a Contact Form 7 form.
4. Add a honeypot field:

```text
[honeypot your-website]
```

5. Save the form.
6. Submit a test message to verify everything works.

### Recommended Defaults

The default configuration is suitable for most websites:

- Honeypot protection enabled
- Timing checks enabled
- 4 second minimum submission time
- 120 minute token lifetime
- Proof of Work disabled unless additional protection is required