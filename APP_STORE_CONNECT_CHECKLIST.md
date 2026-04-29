# App Store Connect Submission Checklist

## App Identity
- [ ] App Name: `OneBoard`
- [ ] Subtitle: Use "AI Keyboard" or similar (not "Translator Keyboard")
- [ ] Description: Mention OneBoard, not "Translator Keyboard"

## URLs (App Store Connect)
- [ ] Privacy Policy URL: `https://oneboard-support.vercel.app/privacy`
- [ ] Terms URL (if required): `https://oneboard-support.vercel.app/terms`
- [ ] Support URL: `https://oneboard-support.vercel.app/support`
- [ ] Marketing URL (optional): `https://oneboard-support.vercel.app`

## App Privacy (App Store Connect)
- [ ] Data collected:
  - Device ID — App Functionality (API auth, rate limiting)
  - Purchase History — App Functionality (subscription entitlement)
- [ ] Data used for tracking: No
- [ ] AI request text handling: Text entered by user is sent to backend when AI features are used
- [ ] Ads / ATT: Advertising SDKs present; ATT prompt shown
- [ ] Clipboard: Local storage only, not sent to servers
- [ ] Speech/Microphone: Used for voice dictation feature
- [ ] Note: Third-party SDK privacy details (Google AdMob, UMP) may need separate declaration

## Review Notes
- [ ] App is iPhone-only (UIDeviceFamily = [1])
- [ ] Custom keyboard requires Full Access for:
  - Network-based AI translation/correction
  - AI writing/compose
  - Voice dictation
  - Shared settings/subscription
- [ ] Subscription products:
  - Pro (monthly/yearly)
  - Premium (monthly/yearly)
- [ ] StoreKit configuration tested

## Vercel Deploy Checklist
- [ ] `OneBoardLegalSite/` deployed to Vercel
- [ ] `/privacy` returns HTTP 200
- [ ] `/terms` returns HTTP 200
- [ ] `/faq` returns HTTP 200
- [ ] `/support` returns HTTP 200
- [ ] Contact email `infoscalibrew@gmail.com` is a real, working email address (temporary — replace with custom domain when available)

## Pre-submission Final Check
- [ ] No user-facing "Translator Keyboard" or "Translator KB" strings remain
- [ ] No `translatorkeyboard.com` URLs in user-facing code paths
- [ ] `UIDeviceFamily = [1]` in both app and extension
- [ ] `PrivacyInfo.xcprivacy` in both main app and extension bundles
- [ ] Release build succeeds with no signing issues
