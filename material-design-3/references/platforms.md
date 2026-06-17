# M3 Across Platforms (Android · iOS · Web · Flutter)

Material 3 is **one design system with several platform implementations**. The
*design tokens are identical across platforms* (same color roles, type scale,
shape, elevation, motion) — only the component library and the way you read a
token differ. Generate a scheme once in the **Material Theme Builder** and export
it per platform; the role names stay the same.

This skill builds **web** UIs. Use this file when the user targets Android, iOS,
Flutter, or cross-platform, so you point them at the right (and *current*)
library instead of a dead one.

## Platform matrix (status verified from github.com/material-components)

| Platform | Use this (current) | Status | Legacy / avoid |
|---|---|---|---|
| **Web** | `@material/web` (Material Web Components) | maintenance, but the current web option; M3 | MDC Web (`@material/*`) — no longer maintained, M2-era |
| **Android** | **Jetpack Compose Material3** (`androidx.compose.material3`) | active, recommended | MDC-Android (Views/XML) — maintenance; Google is "all-in on Compose" |
| **Flutter** | Flutter's built-in `material` library (`useMaterial3: true`, now default) | active | — |
| **iOS** | *No official M3 library.* Use **Compose Multiplatform** or **Flutter** for M3; otherwise Apple **SwiftUI/UIKit** to HIG | — | **MDC-iOS — archived read-only (Dec 2025), Material 2 only.** Do not start new work on it |
| **Cross-platform** | **Compose Multiplatform** (Android/iOS/desktop/web) or **Flutter** | active | — |

⚠️ **Be honest about iOS:** Google never shipped Material **3** for iOS, and the
old MDC-iOS (Material **2**) is archived. If a user wants "Material 3 on iOS,"
the real answers are Compose Multiplatform or Flutter — or implement the M3 spec
manually with these tokens. Apple's own platforms otherwise expect Apple HIG.

## Reading the SAME token on each platform

Color role `primary`:
- Web (CSS): `var(--md-sys-color-primary)`
- Compose: `MaterialTheme.colorScheme.primary`
- Flutter: `Theme.of(context).colorScheme.primary`
- Android XML: `?attr/colorPrimary`

Type role `headline-small`:
- Web: `.md-typescale-headline-small` (or this skill's `.md-headline-small`)
- Compose: `MaterialTheme.typography.headlineSmall`
- Flutter: `Theme.of(context).textTheme.headlineSmall`
- Android XML: `?attr/textAppearanceHeadlineSmall`

Shape `medium`:
- Web: `var(--md-sys-shape-corner-medium)`
- Compose: `MaterialTheme.shapes.medium`
- Flutter: per-widget `shape:` / `RoundedRectangleBorder`
- Android XML: `?attr/shapeAppearanceCornerMedium`

## Per-platform quick start

### Android — Jetpack Compose Material3
```kotlin
// build.gradle: implementation("androidx.compose.material3:material3:<latest>")
MaterialTheme(
  colorScheme = if (isSystemInDarkTheme()) darkColorScheme() else lightColorScheme(),
  // or dynamicDarkColorScheme(context) on Android 12+ for Material You
  typography = Typography(), shapes = Shapes()
) {
  Button(onClick = {}) { Text("Salvar") }      // filled by default
  FilledTonalButton(onClick = {}) { Text("…") }
}
```
M3 Expressive: add the `MotionScheme` (expressive vs standard) and the new
components (ButtonGroup, FloatingActionButtonMenu, SplitButton) from recent
`material3` / `material3-expressive` releases.

### Flutter — built-in Material 3
```dart
MaterialApp(
  theme: ThemeData(useMaterial3: true,
    colorScheme: ColorScheme.fromSeed(seedColor: const Color(0xFF6750A4))),
  home: ...,
);
// FilledButton(onPressed: () {}, child: const Text('Salvar'));
```
`ColorScheme.fromSeed` generates the exact same role set this skill uses.

### Web — `@material/web`
See `references/material-web.md` (CDN setup, catalog, theming with the same
`--md-sys-color-*` tokens). This skill's `m3-components.css` covers what
`@material/web` lacks (app bars, navigation, snackbar, sheets, pickers,
Expressive components).

### iOS
- **Compose Multiplatform:** reuse the Compose Material3 code above; it renders
  natively on iOS. Best path for genuine M3 on iPhone/iPad.
- **Flutter:** the Material 3 widgets render on iOS too.
- **Native SwiftUI/UIKit:** there is no M3 component kit — you'd port the spec by
  hand using these tokens, but Apple platforms conventionally follow Apple HIG.

## Theme Builder export targets
material-foundation.github.io/material-theme-builder exports the generated scheme
as: **Web (CSS)**, **Compose (Kotlin)**, **Flutter (Dart)**, **Android Views
(XML)**, and design tokens (JSON) — all from one seed, so every platform stays in
sync. Swap the exported values into the matching layer (for web, the
`--md-sys-color-*` block in `m3-tokens.css`).

## Authoritative source repos (non-SPA, readable raw)
- Web components: github.com/material-components/material-web
- Android (Views, maintenance): github.com/material-components/material-components-android (`docs/components/*.md` = real specs)
- iOS (archived, M2): github.com/material-components/material-components-ios
- Web legacy (MDC): github.com/material-components/material-components-web
- Compose Material3 API + values: developer.android.com/jetpack/androidx/releases/compose-material3
