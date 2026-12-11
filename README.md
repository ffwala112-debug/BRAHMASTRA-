# Time Changer
Personal Android digital-wellbeing app: 24h Strict Mode, Break Mode (90 min/day, 10-min sessions), separate Emergency Allowance (20 min/24h), Pomodoro, per-app and global limits, website/Shorts/Reels/adult blocking. Dark UI, fully local (see PRIVACY.md).

## Regain-style focus flow
Big focus ring with Pomodoro / Timer / Stopwatch modes. During a focus session only your **Allowed apps** stay usable (allowlist). Stats tab shows 7-day focus chart and top apps. Break Mode and Emergency Allowance stay separate.

## Get the APK from GitHub
1. Create a GitHub repo and push this folder to `main`.
2. Open the **Actions** tab, run **Build APK** (it also runs on every push).
3. Download the `TimeChanger-debug-apk` artifact, unzip, install `app-debug.apk` (allow unknown sources).
4. Open the app > **Setup** tab and enable Accessibility, Usage access and Device admin.

## Honest limitations
- Android cannot offer absolute uninstall protection; device admin + blocking Settings screens while Strict Mode runs is best-effort.
- YouTube/Instagram/browser view IDs can change with app updates; update `BlockerService.kt` if blocking stops working.
- Website blocking only covers supported browsers' address bars.
- Settings are locked while Strict Mode is active; Strict Mode cannot be stopped early by design.
