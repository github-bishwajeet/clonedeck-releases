# CloneDeck brand assets

| File | Use |
| --- | --- |
| `clonedeck-icon.svg` | App icon: mark with the name, on black. Source for the launcher icons. |
| `clonedeck-wordmark.svg` | Horizontal logo on black (slides, banners). |
| `clonedeck-wordmark-dark.svg` | Horizontal logo, tightly cropped, no background. For dark surfaces. |
| `clonedeck-wordmark-inline.svg` | Same crop; the light parts use `currentColor`, so it works on light surfaces too. Used in the install page header. |
| `../favicon.svg`, `../favicon-32.png` | Bracket mark only. The name is unreadable at 16–32 px. |
| `../apple-touch-icon.png`, `../og-image.png` | Home-screen bookmark icon and link-preview card. |

## Android launcher icon

Copy `android/res/*` into the app's `app/src/main/res/`, replacing the existing `ic_launcher*` files.
The manifest should point at `@mipmap/ic_launcher` and `@mipmap/ic_launcher_round`.

- Android 8+ uses the adaptive icon (`mipmap-anydpi-v26`): a black background, with the logo scaled
  to fit the 66 dp safe zone so circle, squircle and teardrop masks never crop it. Android 13+ uses
  the monochrome layer for themed icons.
- Older versions use the full-bleed `ic_launcher.png` and the circular `ic_launcher_round.png`.
- `android/play-store-icon-512.png` is the 512 × 512 Play Store listing icon.

The SVGs here leave out the C2PA `<metadata>` block from the original exports.
