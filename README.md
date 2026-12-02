# HabitFlow Privacy Policy (GitHub Pages)

Static privacy policy site for **HabitFlow** (`com.habitflow.dailyhabits`) for Google Play Console / Data Safety.

This repository is separate from the HabitFlow app and from the Baby Names privacy policy site. It does not modify those projects.

## Public URL (use in Play Console)

After GitHub Pages is enabled:

**https://amalraj7980.github.io/habitflow-privacy-policy/habitflow/privacy-policy/**

Root URL redirects to the same page:

**https://amalraj7980.github.io/habitflow-privacy-policy/**

## Local preview

```bash
cd habitflow-privacy-policy
python3 -m http.server 8080
```

Open http://127.0.0.1:8080/habitflow/privacy-policy/

## Deploy to GitHub Pages

1. Create a new public GitHub repository named `habitflow-privacy-policy` under `amalraj7980` (do not push into HabitFlow or BabyNames-Privacy-Policy).
2. From this folder:

```bash
git init
git add .
git commit -m "Add HabitFlow privacy policy for GitHub Pages"
git branch -M main
git remote add origin https://github.com/amalraj7980/habitflow-privacy-policy.git
git push -u origin main
```

3. In the repository on GitHub: **Settings → Pages → Build and deployment**
   - Source: **Deploy from a branch**
   - Branch: `main` / `/ (root)`
4. Wait 1–2 minutes, then verify the public HTTPS URL loads without login.
5. Paste the privacy policy URL into Google Play Console → App content → Privacy policy.

## Brand assets

App icons were copied from HabitFlow Android resources:

- `assets/habitflow-icon.png` — splash / product mark (header + Open Graph)
- `assets/habitflow-logo.png` / `habitflow-logo-round.png` — launcher icons (favicon)

Colors match HabitFlow theme tokens (`#4B74F7` → `#8168F4`).

## Contact email

The published policy currently lists **careermateai.support@gmail.com** (same developer support address used on the Baby Names privacy site). Confirm this is the address you want on the HabitFlow Play listing, or replace it in `habitflow/privacy-policy/index.html` before submission.

## Verified against HabitFlow source (summary)

| Topic | Finding |
| --- | --- |
| Accounts | None — no sign-in / HabitFlow cloud account |
| Primary storage | Local SQLite (`react-native-quick-sqlite`) |
| Cloud sync | Not implemented; Privacy screen states local-only |
| Backups | User-initiated JSON export/share/restore only |
| Analytics SDKs | None in `package.json` (no Firebase/Sentry/etc.) |
| Crash reporting SDKs | None in current dependencies |
| Notifications | Local via Notifee + Android alarm/notification permissions |
| Microphone | `RECORD_AUDIO` for optional custom voice reminders |
| TTS | On-device via `react-native-tts` / platform TTS |
| Billing | Google Play Billing via `react-native-iap` (Pro plans) |
| Ads | No ad SDKs in current dependencies |
| Android backup | `android:allowBackup="false"` |

## Unresolved / confirm before Play submission

1. **Support email branding** — confirm `careermateai.support@gmail.com` vs a HabitFlow-specific address.
2. **Play Data Safety form** — declare: no account data collected by developer; habit data stored on device; optional microphone audio on device; purchase data handled by Google Play; data may leave device only via user-initiated backup share; no analytics/crash SDKs by HabitFlow.
3. **Internet permission** — present for billing/platform; do not claim “no internet” in Data Safety if Play Billing requires network.
4. **OS / Play diagnostics** — Google may collect limited device/install diagnostics independently; disclose at Play/platform level as required, without claiming HabitFlow operates those services.
5. **Keep policy in sync** — if you later add Firebase, accounts, cloud sync, or analytics, update this site and Data Safety before release.

## Structure

```
habitflow-privacy-policy/
  index.html                      # redirects to nested policy
  404.html
  site.css
  site.js
  favicon.png
  assets/
  habitflow/privacy-policy/
    index.html                    # canonical privacy policy page
  README.md
```
