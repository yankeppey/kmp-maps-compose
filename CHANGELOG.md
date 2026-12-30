# Changelog

## 0.7.1

Based on [android-maps-compose 8.3.0](https://github.com/googlemaps/android-maps-compose).

**SDK Versions:**
- Google Maps iOS SDK: 10.15.0
- Google Play Services Maps: 20.0.0

**Requires:** Kotlin 2.4.20, `compileSdk` 37 (unchanged from 0.7.0)

### Bug Fixes

- **iOS: Fix a memory leak in marker icons** - every conversion of a Skia image to a `UIImage` (Compose-rendered markers and `ImageBitmap`-based `BitmapDescriptor`s) kept an extra reference to the `CGImage` it created, so the icon's pixel buffer was never freed even after the marker went away. Apps whose marker icons are re-rendered often accumulated memory steadily. Thanks to @necatisozer (#31)

### Other Changes

- Updated AGP to 9.5.3, Gradle to 9.9.4, spm4Kmp to 1.11.0. The spm4Kmp update lets the library build from source under Xcode 27, where `swift build` changed its output layout
- `kmp-maps-compose-utils` no longer depends on `components-ui-tooling-preview`, which it never used

## 0.7.0

Based on [android-maps-compose 8.3.0](https://github.com/googlemaps/android-maps-compose).

**SDK Versions:**
- Google Maps iOS SDK: 10.15.0
- Google Play Services Maps: 20.0.0

**Requires:** Kotlin 2.4.20, `compileSdk` 37

### Breaking Changes

- **Kotlin 2.4.20 required** - the iOS artifacts are klibs, whose ABI version follows the compiler that produced them, so a consumer on Kotlin 2.3.x cannot read them (`incompatible ABI version`). Pinning the language version does not help: the cinterop klibs carry the compiler's version regardless. Upgrading Kotlin alongside this release is not optional
- **`compileSdk` 37 required** - Compose Multiplatform 1.12.1 resolves androidx.compose 1.12.1, whose AAR metadata demands it. The published modules declare it as their `minCompileSdk`
- **iOS x86_64 (Intel simulator) dropped** - only `iosArm64` and `iosSimulatorArm64` are published. Intel Macs are no longer a supported simulator host
- **Public types are no longer data classes** - `StyleSpan`, `Group`, `ElementTransition`, `TransitionPlan`, `VisualElement.ClusterElement` and `VisualElement.ItemElement` are plain classes now, so `componentN()` destructuring is gone and `copy()` remains only on `StyleSpan`. Structural equality is unchanged — `equals`/`hashCode` are hand-written. A data class publishes its whole property list in the ABI, so adding one property later would break every consumer; see [Public API challenges in Kotlin](https://jakewharton.com/public-api-challenges-in-kotlin/)
- **Clustering quadtree internals are internal** - `clustering.algo.Bounds` and `clustering.algo.Point` were public by accident and are no longer part of the API

### Bug Fixes

- **Published klibs no longer carry build-machine paths** - every release so far shipped cinterop manifests whose `linkerOpts` named the CI runner's directories, so consumers saw `ld: warning: search path ... not found` on every iOS link. spm4Kmp 1.9.6-beta2 adds `publishSafe`, which keeps them out, and CI now fails if they come back (#10, #20)

### Other Changes

- Updated Kotlin to 2.4.20, Compose Multiplatform to 1.12.1, AGP to 9.4.1, Gradle to 9.7.1, androidx-core to 1.19.0, Google Maps iOS SDK to 10.15.0
- `GoogleMap` is annotated `@UiComposable`, which silences applier-target warnings at call sites
- The public ABI of both modules is now dumped under `api/` and checked on every build

## 0.6.1

Based on [android-maps-compose 8.3.0](https://github.com/googlemaps/android-maps-compose).

**SDK Versions:**
- Google Maps iOS SDK: 10.8.0
- Google Play Services Maps: 20.0.0

### Bug Fixes

- **iOS: Fix `newLatLngBounds` padding interpretation** - `CameraUpdateFactory.newLatLngBounds` takes padding in physical pixels (Android SDK convention), but on iOS the value was passed unscaled to `cameraForBounds:insets:`, which expects points. On 2-3x displays the effective padding was inflated by the screen scale, and when the insets exceeded the viewport the SDK silently fell back to minimum zoom, showing the whole world. The padding is now converted via the view's display scale, so the same value produces the same visual result on both platforms. If you previously worked around this by pre-dividing the padding on iOS, remove the workaround (#12)

## 0.6.0

Based on [android-maps-compose 8.3.0](https://github.com/googlemaps/android-maps-compose).

**SDK Versions:**
- Google Maps iOS SDK: 10.8.0
- Google Play Services Maps: 20.0.0

### Features

- **`WmsTileOverlay` composable** - Cross-platform Web Map Service (WMS) tile overlay support in `kmp-maps-compose-utils`. Converts tile coordinates to EPSG:3857 bounding boxes and fetches WMS tiles via platform-specific HTTP (ports googlemaps/android-maps-compose#884)

### Bug Fixes

- **iOS: Fix dynamic MapProperties and MapUiSettings not updating** - Properties like `mapType`, `isTrafficEnabled`, and UI settings were captured once during subcomposition setup and never updated on iOS. Introduced `MapUpdaterState` following the android-maps-compose pattern to ensure dynamic changes are reflected (regression since 0.3.0)

### Other Changes

- Applied Compose stability configuration to `kmp-maps-compose-utils` module, matching upstream (ports googlemaps/android-maps-compose#874)
- Updated maps-compose to 8.3.0, Kotlin to 2.3.20, Compose Multiplatform to 1.10.3, Gradle to 9.4.1, BuildKonfig to 0.18.0, spmForKmp to 1.7.0

## 0.5.0

Based on [android-maps-compose 8.2.0](https://github.com/googlemaps/android-maps-compose).

**SDK Versions:**
- Google Maps iOS SDK: 10.8.0
- Google Play Services Maps: 20.0.0

### Features

- **`TileOverlay` composable** - Cross-platform tile overlay support wrapping `TileProvider`/`TileOverlay` on Android and `GMSSyncTileLayer` on iOS. Includes `TileOverlayState` for cache management, with fadeIn, transparency, visibility, and zIndex properties.
- **`clusterItemDecoration`** - New parameter on all `Clustering` overloads for rendering additional map content (circles, polylines, etc.) alongside each unclustered item, matching android-maps-compose 8.2.0

### Breaking Changes

- **`clusterItemDecoration` signature** - Changed from `(T) -> Unit` to `(T, LatLng) -> Unit` so decorations receive the animated position during cluster transitions

### Other Changes

- Updated maps-compose to 8.2.0, Compose Multiplatform to 1.10.2, AGP to 9.1.0

## 0.4.0

Based on [android-maps-compose 8.1.0](https://github.com/googlemaps/android-maps-compose).

**SDK Versions:**
- Google Maps iOS SDK: 10.8.0
- Google Play Services Maps: 20.0.0

### Features

- **Marker Clustering** - New `kmp-maps-compose-utils` module with Compose-first marker clustering. Includes `NonHierarchicalDistanceBasedAlgorithm` ported from android-maps-utils, animated split/merge transitions, and `DefaultClusterContent` matching android-maps-utils visual appearance. ([#6](https://github.com/yankeppey/kmp-maps-compose/issues/6))
- **`MapStyleOptions`** - New expect/actual class for custom map styling via JSON from the [Google Maps Styling Wizard](https://mapstyle.withgoogle.com/). Use `MapStyleOptions.fromJson()` with `MapProperties`. ([#5](https://github.com/yankeppey/kmp-maps-compose/issues/5))
- **`MapEffect` composable** - Cross-platform access to the underlying native map object (`GoogleMap` on Android, `GMSMapView` on iOS) via `NativeMap` type alias

### Improvements

- **iOS: Improved composable-to-UIImage rendering** - Rewritten rendering pipeline for marker and info window image capture

## 0.3.0

Based on [android-maps-compose 8.1.0](https://github.com/googlemaps/android-maps-compose).

**SDK Versions:**
- Google Maps iOS SDK: 10.8.0
- Google Play Services Maps: 20.0.0

### Breaking Changes

- **CameraUpdate-based API** - `animate()` and `move()` now take a `CameraUpdate` parameter instead of `CameraPosition` directly. Use `CameraUpdateFactory.newCameraPosition()`, `CameraUpdateFactory.newLatLngZoom()`, or `CameraUpdateFactory.newLatLngBounds()` to create updates. This aligns the API with android-maps-compose.
- **`animateToBounds()` removed** - Use `animate(CameraUpdateFactory.newLatLngBounds(bounds, padding))` instead.
- **`visibleBounds` removed** - Use `cameraPositionState.projection?.visibleBounds` instead, querying it when `isMoving` becomes false.
- **Default animation duration changed** - `animate()` now defaults to `Int.MAX_VALUE` (SDK default duration) instead of 300ms. Pass an explicit `durationMs` to control duration.
- **`rememberCameraPositionState` `key` parameter removed** - The function now uses positional `rememberSaveable` scoping.

### Features

- **`CameraUpdateFactory`** - New factory object with `newCameraPosition()`, `newLatLngZoom()`, and `newLatLngBounds()` methods matching the android-maps-compose API
- **`currentCameraPositionState`** - Composables inside `GoogleMap` content can now access the camera state implicitly via `currentCameraPositionState`, matching the android-maps-compose API
- **Camera state saved across configuration changes** - `rememberCameraPositionState()` now uses `rememberSaveable`, so camera position survives configuration changes and process death on Android
- **iOS: Coroutine-aware `animate()`** - `animate()` now properly suspends until the animation completes and supports cancellation, matching Android behavior. Uses `CATransaction.setCompletionBlock` for completion detection; cancellation snaps the camera to stop the animation.
- **iOS: Custom animation duration** - The `durationMs` parameter is now forwarded to the native SDK via `CATransaction.setAnimationDuration()`
- **iOS: Deferred camera operations** - `animate()` and `move()` called before the map is available are now deferred and executed when the map becomes available, matching Android behavior

### Architecture

- **`CameraPositionState` is now `expect/actual`** - On Android, delegates directly to android-maps-compose's `CameraPositionState` (single source of truth, no bidirectional sync). On iOS, manages `GMSMapView` directly via `setMap()`.
- **iOS: Node-based map property management** - Introduced `IOSMapPropertiesNode` for managing map properties, UI settings, content padding, and camera state binding via the Compose node tree, replacing the imperative `UIKitView` update approach.

### Other Changes

- Updated Kotlin to 2.3.10, Compose Multiplatform to 1.10.1, AGP to 9.0.1
- Updated maps-compose to 8.1.0, Gradle to 9.3.1

## 0.2.0

Based on [android-maps-compose 8.0.0](https://github.com/googlemaps/android-maps-compose).

**SDK Versions:**
- Google Maps iOS SDK: 10.8.0
- Google Play Services Maps: 20.0.0

### Features

- **Styled Polylines** - Added support for gradient and stamped polylines via new `StyleSpan`, `StrokeStyle`, and `StampStyle` APIs
- **Projection API** - Added `CameraPositionState.projection` for coordinate/screen conversions and `visibleBounds` for tracking the visible map region
- **Compose Resources Integration** - Added `rememberBitmapDescriptor()` for easy loading of marker icons from Compose Resources

### Fixes

- Fixed camera position feedback loop causing map trembling on Android
- Fixed Android camera position not updating on user gestures
- Fixed `@GoogleMapComposable` annotation mismatch warnings

### Other Changes

- Updated to Gradle 9.3.0 and AGP 9.0.0
- Updated Google Maps SDK versions
- Improved Compose stability configuration
