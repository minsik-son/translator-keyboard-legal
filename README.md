# OneBoard Legal & Support Site

Static site for OneBoard iOS keyboard app legal pages.

## Pages

- `/privacy` — Privacy Policy
- `/terms` — Terms of Use
- `/faq` — FAQ
- `/support` — Support & Contact

## Deploy to Vercel

```bash
cd OneBoardLegalSite
vercel
```

Or connect the `OneBoardLegalSite/` directory to Vercel via GitHub integration.

## Local Preview

```bash
cd OneBoardLegalSite
python3 -m http.server 8001
# Open http://127.0.0.1:8001
```

## Support email

Current support email: `infoscalibrew@gmail.com` (temporary; can be replaced with a custom domain/email later).

## TODO before App Store submission

- [ ] Verify `infoscalibrew@gmail.com` actually receives mail before App Store submission
- [ ] Verify all four routes return HTTP 200 on the deployed Vercel URL
- [ ] Confirm Privacy Policy accurately reflects current app data practices
