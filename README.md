# APK Factory (Lexora)

Template repository. Every project pushed here (or created from this template) is built into an APK by GitHub Actions and published as a GitHub Release automatically.

## Supported project types (auto-detected at repo root)
- Native Android (Gradle / gradlew)
- Flutter (pubspec.yaml)
- React Native (package.json with react-native)
- Capacitor / Ionic (capacitor.config.*)
- Plain web app (index.html) -> wrapped into an Android WebView app with Capacitor
- Python Kivy (buildozer.spec)

## Agent procedure (for any Hark/AI agent)
1. Create a new repo from this template:
   POST https://api.github.com/repos/<OWNER>/apk-factory/generate  {"owner":"<OWNER>","name":"<project-name>","private":true}
2. Push the project source to the repo root on branch `main` (git push, or the Contents API).
3. The workflow `Build APK & Release` runs automatically on push to main.
4. When it finishes, the APK is attached to a Release named `<project> build <N>` (tag `build-<N>`), marked Latest.
   Direct download: https://github.com/<OWNER>/<project-name>/releases/latest
   (private repos need sign-in; make the repo public or use the API asset download with the token.)
5. For a versioned release push a tag: `git tag v1.0.0 && git push --tags`.
6. If the run fails: GET /repos/<OWNER>/<repo>/actions/runs?per_page=1 then /jobs, read the failing step log, fix, push again.

## Signing
Repo/Org secrets (optional): KEYSTORE_BASE64, KEYSTORE_PASSWORD, KEY_ALIAS, KEY_PASSWORD.
Without them a temporary key is generated each build (fine for testing, but updates over an installed app need the same key — set the secrets for production).
