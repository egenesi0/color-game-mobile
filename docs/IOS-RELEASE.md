# iOS release builds (no Mac needed)

`.github/workflows/ios.yml` builds a signed App Store build on a GitHub macOS
runner (Xcode 26) with fastlane and uploads it to App Store Connect. The repo is
public, so the macOS minutes are free.

- Signing uses [fastlane match](https://docs.fastlane.tools/actions/match/): the
  Apple Distribution certificate and the App Store profile live, encrypted, in a
  separate **private** repo. One certificate is reused by every run, so runs
  don't pile up certificates in the Apple account.
- The version comes from `versionName` in `android/app/build.gradle`, so both
  stores ship the same version. The build number is the latest TestFlight build
  for that version + 1.
- `ITSAppUsesNonExemptEncryption = false` in `Info.plist` answers the export
  compliance question for every build (the app uses no encryption of its own).

## One-time setup

1. **App Store Connect API key** (Users and Access → Integrations → App Store
   Connect API → Team Keys → +). Role **Admin**: match needs it to create the
   certificate. Download the `.p8` (only possible once) and note the Key ID and
   the Issuer ID shown above the list.
2. **Team ID**: developer.apple.com/account → Membership details.
3. **Certificates repo**: create an empty **private** GitHub repo, e.g.
   `ios-certificates`.
4. **Token for it**: a fine-grained personal access token with access to only
   that repo, permission *Contents: Read and write*. Then:
   `printf '%s' 'GITHUB_USERNAME:TOKEN' | base64 -w0`
5. **Repo secrets** (color-game-mobile → Settings → Secrets and variables → Actions):

   | Secret | Value |
   |---|---|
   | `APPLE_TEAM_ID` | Team ID from step 2 |
   | `ASC_KEY_ID` | Key ID from step 1 |
   | `ASC_ISSUER_ID` | Issuer ID from step 1 |
   | `ASC_KEY_P8` | whole contents of the `.p8` file, `-----BEGIN…` lines included |
   | `MATCH_GIT_URL` | `https://github.com/OWNER/ios-certificates.git` |
   | `MATCH_GIT_BASIC_AUTHORIZATION` | output of the command in step 4 |
   | `MATCH_PASSWORD` | a new passphrase you keep (it encrypts the certificates) |

6. **Actions → iOS release → Run workflow → lane `certificates`** once. It
   creates the certificate and profile and pushes them to the certificates repo.
   Run it again when the certificate expires (one year).

## Each release

- Bump `versionName` (and `versionCode`) in `android/app/build.gradle`, then push
  a `v*` tag: `release.yml` builds Android, `ios.yml` builds iOS. Or run
  **iOS release** by hand with lane `release`.
- After processing (15–30 minutes) the build is in App Store Connect →
  TestFlight. Select it in the App Store version and submit for review there.
