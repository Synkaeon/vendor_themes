# Synkaeon Theme Repository

Downloadable styles for Synkaeon. [Theme Store][1] and [Aeon Lab][2] read the lists here, so new
styles arrive without a system update.

## What's here

| Folder | Styles | Opened by | Files | Overlay category (`android.theme.customization.`) | Limit |
|---|---|---|---|---|---|
| `backgestures` | Back gesture arrows | Theme Store | `.apk` | `back_gesture` | 4 MiB |
| `batterystyles` | Battery icon themes | Theme Store | `.apk` | `battery_style` | 4 MiB |
| `charginganimations` | Charging animations | Theme Store | `.apk` | `charging_animation` | 16 MiB |
| `iconpacks` | Icon packs | Theme Store | `.apk` | `icon_pack.*` | 4 MiB |
| `signalicons` | Signal icons | Theme Store | `.apk` | `signal_icon` | 4 MiB |
| `wifiicons` | Wi-Fi icons | Theme Store | `.apk` | `wifi_icon` | 4 MiB |
| `bootanimation` | Boot animations | Aeon Lab | `.zip` | | 100 MiB |
| `emoji` | Emoji fonts | Aeon Lab | `.ttf`, `.otf` | | 128 MiB |

Each folder has a list with the same name, such as `wifiicons/wifiicons.json`. It holds the name,
size and SHA-256 of every file, and a download that doesn't match its size or checksum is refused.
GitHub doesn't take files over 100 MB, whatever the limit of the folder is.

## Adding a style

1. Put the file in its folder. Use only letters, digits, `.`, `_` and `-` in the name.
2. Run the script of that folder from the root of the repository, for example:

   ```bash
   python3 wifiicons/gen_wifiicons_json.py
   ```

3. Check the name it gave the style in the list. You can edit it by hand, and the script keeps it.
4. Commit the file and the list together. Raise the `versionCode` when you update an overlay.

The scripts need:

- **Overlays:** `aapt2`, from `$AAPT2` or `PATH`
- **Boot animations:** Pillow, to make a preview when there is none
- **Emoji:** fontTools, to make the small preview font

Some styles have rules of their own:

- **Icon packs** are one overlay for each part. Their package names differ only in the last segment
  (`com.android.theme.icon_pack.<id>.<part>`), and every pack needs one in the
  `icon_pack.android` category.
- **Boot animations** are named `bootanimation_<id>.zip`, with an `<id>` in lower case letters,
  digits and `_`. The zip must be stored without compression. The preview is `<id>.png`.

## Credits

The styles belong to their authors, so check the license of each before using it elsewhere. The
layout of the lists and most of the scripts come from the
[crDroid theme repository](https://github.com/crdroidandroid/android_vendor_themes), and this
repository started from the theme repository of AxionOS.

[1]: https://github.com/Synkaeon/packages_apps_ThemeStore
[2]: https://github.com/Synkaeon/packages_apps_AeonLab
