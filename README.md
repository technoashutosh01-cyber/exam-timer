# Exam Timer

Exam countdown, stopwatch aur ghadi ek hi app mein. Ret ghadi, block aur digital countdown ke saath.

## GitHub par daalne ke steps

1. GitHub par **New repository** banao (naam: `exam-timer`).
2. Is zip ko extract karo. Phir repo mein **Add file > Upload files** dabake saari files aur folders (`docs`, `package.json`, `capacitor.config.json`, `.gitignore`, `README.md`) drag karke daalo. **Commit changes** dabao.
3. Folder `.github` kabhi-kabhi upload nahi hota (chhupa hua folder hai). Agar Actions tab mein "Build APK" na dikhe to:
   - **Add file > Create new file** dabao.
   - Naam mein yeh likho: `.github/workflows/build-apk.yml`
   - `build-apk.yml` file ka poora text copy-paste karo, aur commit karo.

## APK banane ke liye

1. Repo mein **Actions** tab kholo.
2. **Build APK** chuno, phir **Run workflow** dabao (ya koi bhi nayi commit karo).
3. 4 se 6 minute baad run poora hone par, us run ke neeche **Artifacts** mein `exam-timer-apk` hoga. Use download karo.
4. Zip khol ke `app-debug.apk` ko phone mein bhejo aur install karo. Phone ki settings mein "Unknown sources" ki ijazat deni padegi.

## Bina APK ke, seedha app jaisa chalane ke liye (GitHub Pages)

1. Repo mein **Settings > Pages** kholo.
2. **Deploy from a branch** chuno. Branch `main` aur folder `/docs` chuno. Save karo.
3. Link banne ke baad (1 se 2 minute) phone ke Chrome mein kholo. Menu mein **Add to Home screen** dabao.

## Note

- App ka data phone mein hi save hota hai (localStorage).
- Fonts (Sora, Orbitron) internet se aate hain. Bina internet ke phone ka normal font dikhega.
- Play Store par daalna ho to alag se signed release APK chahiye hoga.

## Custom app icon

The selected CA Exam Timer icon is included at `assets/icon-only.png` (1024x1024). The GitHub Actions workflow generates Android launcher icons automatically. To change it later, replace this file with another square PNG and run the workflow again.
