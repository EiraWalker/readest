# Private S3 on Windows and Android

This build uses a personal S3-compatible bucket for the library, replica data,
resource bundles, reading statistics, and sync-passphrase metadata. It does not
require a Readest account or a separate API/database deployment.

A new library binds to one bucket; use a separate application data directory for
another library. The normal build remains available with its existing account
and provider behavior.

## Build and run

The fork's **Release Readest Private** GitHub Actions workflow uses the
upstream release build steps for the Windows x86_64 NSIS installer and portable
ZIP, and the Android ARM64 APK. Successful builds triggered by a push to
`main` publish a fork Release tagged `v…-private-s3.main.<run-id>`, with the
tag pointing to the built commit. Other branch builds upload Actions artifacts.
Publishing an existing `v…-private-s3.…` Release manually also builds its assets.

The main workflow includes the Android APK in the Release when all three fork
signing secrets are configured: `PRIVATE_S3_ANDROID_KEY_ALIAS`,
`PRIVATE_S3_ANDROID_KEY_PASSWORD`, and `PRIVATE_S3_ANDROID_KEY_BASE64`. Use the
existing release certificate to upgrade a previously installed private APK in
place. Without these secrets, main still publishes Windows downloads and keeps
the test-signed Android APK in Actions artifacts. Manual Releases require the
Android signing secrets.

On Windows the application identifier is **com.readest.private-s3**, the URL
scheme is **readest-private**, and the library lives in **ReadestPrivate**
adjacent to the executable. To upgrade a portable installation, back up the
installation and library first, then replace only the executable. Keep the
installation path, WebView2 profile and OS account so settings and saved
credentials stay accessible. For an independent portable library, put the
executable in a separate directory. To isolate its WebView2 storage, use the
bundled **Start Readest Private.cmd** as in v0.12.17. It sets
`WEBVIEW2_USER_DATA_FOLDER` to the adjacent **WebView2** directory.

The Windows installer installs for the current user. The private build leaves
shared Windows file associations and the ordinary app's Explorer thumbnail
handler alone.

The Android package is **com.bilingify.readest.private**. It stores the library
in its application sandbox alongside the ordinary app's independent sandbox.
Install releases from [the fork's GitHub Releases](https://github.com/EiraWalker/readest/releases).

To reproduce the Windows build with the official toolchain and project setup,
run this from `apps/readest-app`:

```powershell
pnpm tauri build --target x86_64-pc-windows-msvc --config src-tauri/tauri.private-s3.conf.json --bundles nsis
```

For Android, follow the workflow's Android setup and enable the private
application ID before building:

```powershell
$env:NEXT_PUBLIC_PRIVATE_S3 = 'true'
pnpm tauri android build -t aarch64 --apk --config src-tauri/tauri.private-s3.conf.json --config src-tauri/tauri.private-s3.android.conf.json
```

In Settings → Integrations → S3, configure the private bucket. Qiniu's North China
region uses **cn-north-1** and **https://s3.cn-north-1.qiniucs.com**. Use the actual
S3 bucket name shown by the provider. Credentials are entered separately on each
device and stored in Windows Credential Manager or Android's native secure store;
only a device-local reference is written to configuration. Settings replicas
and new backups always exclude both keys and the reference, including when
the user elects to back up other account credentials.

Legacy backups created with credentials can still be restored into a fresh
library or the same configured space. Restore imports the S3 keys into a new
local secure-store entry. An existing library bound to a different space keeps
its connection and keys.

The first connection binds the library to that endpoint and bucket. To rotate
credentials, disconnect and reconnect the same space with the replacement keys.
A different space requires a separate library; remote settings cannot redirect
this library's S3 connection.

Manage Sync remains available from the settings menu and Integrations. It uses
the existing category switches and optional sync-passphrase controls. The private
build removes Readest Cloud, official Voice, the official DeepL proxy, and email
inbox entry points. Local and independently configured providers remain available.

## Data behavior

- Books, covers, progress and annotations use the existing file-sync format and
  merge rules. Their triggers, retries, deletion semantics and existing concurrent
  write limitations remain unchanged.
- OPDS retains an existing local settings limitation: a reader window holding old
  settings can overwrite a catalog change when it later saves. Close reader
  windows before editing OPDS catalogs.
- Replica categories keep their existing adapters and CRDT merge rules. Each
  device writes its cumulative category state independently. Pulls discover
  device objects rather than treating a device clock as a global arrival cursor.
- Incremental pulls acknowledge local metadata application separately from fetch.
  Unchanged acknowledged rows do not overwrite later local edits; unsuccessful
  application or decryption remains eligible for retry. This acknowledgement is
  session-local, and startup still performs a full pull. Binary download and
  repair retries retain their existing behavior.
- Application also rechecks local preparation, queued uploads and later committed
  state after asynchronous reads or decryption. An older response waits for a
  later pull instead of replacing an edit being prepared or uploaded. Field clocks
  are assigned before encryption so a slow earlier encryption cannot win over a
  later edit.
- Settings wait for the first remote read. An empty space receives locally saved
  preferences, including changes saved before connecting and restarting. An
  existing space applies its settings first instead of receiving device defaults.
- When Windows WebView2 provides Web Locks, windows sharing a profile serialize
  replica, salt, and statistics writes by space and device. This does not change
  the existing file-sync engine's concurrent-write limits.
- Dictionary and texture bundles retain the existing file-first, manifest-last
  transfer and integrity checks. Fonts upload and download through the official
  file-sync font index. Legacy font replica rows and bundles can still be read
  where the official index has no entry. An activated legacy font is eligible
  for upload to the new index on the normal font sync pass. v0.12.17 can still
  see its legacy font objects. It cannot read fonts first published in the new
  index.
- Reading statistics retain their independent event identity and longer-duration
  merge rules. The same cumulative per-device objects carry deletions through
  the new statistics controls.
- Only the fields already covered by optional credential encryption are encrypted.
  Books and notes do not gain a new whole-library encryption layer or passphrase.
- Encrypted replica values are stored separately from mutable metadata. Forgetting
  a passphrase publishes a reset and removes revoked ciphertext objects without
  overwriting another device's metadata. Late revoked ciphertext is ignored and
  cleaned on subsequent synchronization. Bucket version-history erasure is not
  part of this feature.

The Qiniu endpoint tested during implementation accepts stale **If-Match** PUTs.
The private replica transport therefore does not rely on conditional writes for
correctness.

## Acceptance

Use two independent application directories and WebView profiles with the same
bucket and distinct device identities. Exercise actual import, reading, notes,
settings, statistics, resource transfers, restarts, credential storage and the
existing passphrase flow. Block official account/storage/sync APIs during these
flows. Keep regular update checks separate from the sync network assertion.

The Windows single-instance plugin is keyed by application identifier. With one
private binary, run the two profiles in sequence; two simultaneous windows require
separate test identifiers. Never use the daily installation for acceptance.

Requirements and scope: [Issue #5](https://github.com/EiraWalker/readest/issues/5).
