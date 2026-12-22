# NEXORA GOD MODE

Android-first control center built as a separate app from the original NEXORA game.

## Included in this foundation
- Mobile-first dashboard and navigation.
- Local Memory Engine (notes stored on this device).
- Plugin Hub foundation.
- File Center (reads metadata for files you explicitly select; no upload).
- Basic Security overview.
- Original NEXORA game preserved at `www/game/index.html`.
- Original uploaded project archive preserved at `legacy/NEXORA-master-original.zip`.
- Capacitor Android 8.6.0 configuration and GitHub Actions debug APK workflow.

## App identity
- App name: NEXORA GOD MODE
- Android ID: `com.nexora.godmode`
- Web entry: `www/index.html`

The legacy migration app ID is intentionally not reused.

## Push this project from Android / Termux
1. Extract this ZIP into `~/NEXORA-GOD-MODS`.
2. Make sure GitHub CLI is authenticated:
   ```sh
   gh auth login
   gh auth setup-git
   ```
3. From the project folder, run:
   ```sh
   git init
   git branch -M main
   git remote add origin https://github.com/Ksatria01/NEXORA-GOD-MODS.git
   git add .
   git commit -m "feat: add NEXORA God Mode foundation"
   git push -u origin main
   ```
   If `origin` already exists, use `git remote set-url origin https://github.com/Ksatria01/NEXORA-GOD-MODS.git`.

## Build APK
After the first push, open GitHub → Actions → **Build NEXORA God Mode APK** → Run workflow. Download the `nexora-god-mode-debug-apk` artifact when the run succeeds.

## Safety / preservation
- The original game is kept separately under `www/game/`.
- Legacy save key `kf_save_v2` and completion key `nexora_campaign_completed_v1` are not changed by the dashboard.
- The historical Level 24 recovery candidate is not auto-imported.
- Memory notes use the `nexora.godmode.*` namespace.
- AI provider is not connected yet. Never put private API keys or service-role credentials in client-side code.
- File Center does not upload selected files.
