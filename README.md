# App Module Builder

Extensive app builder based on [j-hc](https://github.com/j-hc/revanced-magisk-module).

## Customization & Usage

 * Customize config.toml file to select apps and patches.
 * Run the build workflow in the Actions tab.
 * Grab your modules and APKs from the Releases section.

## Obtainium

Numbered releases (`16`, `17`, etc.) are joint builds and Magisk module updates.
**They are not app versions.** A build may include only Twitter and no Photos update.

APKs are also published per app with the version in the tag, for example
`googlephotos-devanced-v7.92.0.977185651`. The **Publish existing APKs for Obtainium**
workflow recovers the latest existing APKs from the numbered releases without
rebuilding them or changing their signatures. New builds keep these releases
up to date automatically. Rebuilding the same version keeps the originally
published APK.

### Fixing an existing entry

In Obtainium, open the app and edit its source options using the URL
`https://github.com/Jalec88/Morphe-apps` and these settings:

| Setting | Value |
| --- | --- |
| Release title filter | One of the filters in the table below |
| APK filter | One of the filters in the table below |
| Fall back to older releases | Enabled |
| Use title as version | Disabled |
| Trim version / regular expression | `(?<=-v).+` |
| Match group | `$0` |
| Installed version detection/reconciliation | Enabled |
| Use version code as version | Disabled |
| Use release date as version | Disabled |
| Sort releases | Release date |

| App | Title filter | APK filter |
| --- | --- | --- |
| Google Photos | `^googlephotos-devanced [0-9]` | `^googlephotos-devanced-v.*-all\.apk$` |
| YouTube | `^youtube-morphe [0-9]` | `^youtube-morphe-v.*-all\.apk$` |
| YouTube Music | `^music-morphe [0-9]` | `^music-morphe-v.*-(arm64-v8a\|arm-v7a)\.apk$` |
| Reddit | `^reddit-morphe [0-9]` | `^reddit-morphe-v.*-all\.apk$` |
| Twitter | `^twitter-piko [0-9]` | `^twitter-piko-v.*-all\.apk$` |

For Music, keep the automatic architecture selection. Do not select
`module.zip` files as the APK.

**“This app config may prevent updates”**: tap the warning to see its cause.
If it says several recent releases were filtered out, that is expected in this
shared repository: they may belong to other apps. In that entry's update-health
options you can disable only the **filtered releases** check. Keep the other
checks; a network, download or install error requires reading its specific
message. This setting does not create new updates.

Save and check for updates again. Photos should show its APK version (for example
`7.92.0.977185651`) instead of `16`. These settings apply on the phone: changes
to the repository do not edit entries already saved in Obtainium. There is no
need to uninstall Google Photos.

## Building Locally

### On Termux
bash build-termux.sh

### On Linux
$ git clone <your-repo-url> --depth 1
$ cd <your-repo-folder>
$ ./build.sh
