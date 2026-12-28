# Neko Vault — Android starter project

This packages the current Neko Vault HTML prototype inside a native Android shell using Capacitor.

## Important status
- This is a starter project, not a compiled APK.
- The included HTML prototype is still a prototype. It has not had a security audit.
- Do not store real or important passwords in it yet. Test with dummy entries only.
- The biometric plugin dependency is included, but fingerprint unlock is NOT wired into the app UI yet.
- Before using this as a real password manager, the storage/encryption design needs a security review and native secure-storage integration.

## Build the APK in GitHub Actions
1. Create a new empty GitHub repository.
2. Upload the contents of this folder to the repository (keep the `.github/workflows/android-apk.yml` file).
3. Open the repository's **Actions** tab.
4. Select **Build Neko Vault APK**, then tap **Run workflow** (or push to `main`).
5. When the workflow finishes, open the run and download the `Neko-Vault-debug-APK` artifact.
6. Extract the downloaded artifact ZIP to get `app-debug.apk`.

The workflow creates a debug APK for testing. It is not a Play Store release build and is not signed with a personal release key.

## App identity
- App name: Neko Vault
- Android application ID: com.nekovault.app
- Theme: black, Rosé pink, dark purple
