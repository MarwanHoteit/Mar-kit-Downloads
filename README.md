# Mar-kit downloads

Installers for the Mar-kit apps. The latest files are on the **[Downloads release](../../releases/tag/apps)**,
and the buttons on https://app.mar-kitsolutions.com/ link straight to them.

| App | Windows | Mac (Apple chip / Intel) | Android |
|---|---|---|---|
| Mar-kit POS | `mar-kit-pos-windows.exe` | `mar-kit-pos-mac-arm64.dmg` / `-x64.dmg` | `mar-kit-pos.apk` |
| Mar-kit Restaurant | `mar-kit-restaurant-windows.exe` | `mar-kit-restaurant-mac-arm64.dmg` / `-x64.dmg` | `mar-kit-restaurant.apk` |
| Eshterak Kahraba | `eshterak-kahraba-windows.exe` | `eshterak-kahraba-mac-arm64.dmg` / `-x64.dmg` | `eshterak-kahraba.apk` |
| Mar-kit Delivery | `mar-kit-delivery-windows.exe` | `mar-kit-delivery-mac-arm64.dmg` / `-x64.dmg` | `mar-kit-delivery.apk` |

The programs are not signed by Microsoft or Apple yet:
- **Windows:** "Windows protected your PC" → More info → Run anyway.
- **Mac:** the first time, System Settings → Privacy & Security → Open Anyway.
- **Android:** allow installing apps from your browser or files app when asked.

## How the files get here

- **Windows and Mac:** Actions → **Build installers** → Run workflow (all four apps, or one). GitHub builds them
  from the private program repositories (read with read-only deploy keys kept as secrets here) and the latest
  POS project, then replaces the files on the release. The file names never change, so the website's links stay right.
- **Android:** built on the vendor's PC (the signing key lives only there) and uploaded with
  `gh release upload apps <file> --clobber -R MarwanHoteit/Mar-kit-Downloads`.
