# Nearby Eats

HarmonyOS smart watch app for browsing sample restaurants in four categories (Cafe, Fast Food, Dessert, Street Food). Each `ArcList` card shows rating, open state and the distance from the watch's live location; a heart saves the restaurant as a favorite, and a tap opens the details page. The 12 restaurants are hard-coded with coordinates in Istanbul; there is no restaurant API. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | Smart wearable (HarmonyOS watch), `deviceTypes: ["wearable"]` |
| Language | ArkTS with ArkUI, Stage model, `Navigation` with a router map |
| SDK | HarmonyOS 6.0.0(20), target and compatible (`build-profile.json5`); model version 6.0.1 |
| Kits | Location Kit (`geoLocationManager`), Ability Kit (`abilityAccessCtrl`), ArkUI (`ArcList`), `@ohos.data.preferences` |
| Permissions | `ohos.permission.LOCATION`, `ohos.permission.APPROXIMATELY_LOCATION` |
| Bundle name | `com.hmosdemos.wearable.nerabyeats` (spelled this way in `AppScope/app.json5`) |

## Layout

| Path | Role |
|---|---|
| `entry/src/main/ets/entryability/EntryAbility.ets` | Puts `context` in `AppStorage`, requests the location permissions |
| `entry/src/main/ets/pages/Index.ets` | Favorites and Category buttons; hosts `Navigation` |
| `entry/src/main/ets/pages/CategoryPage.ets` | 2x2 category grid; passes the category title as route parameter |
| `entry/src/main/ets/pages/RestaurantPage.ets` | Restaurant data, category filter, distance, favorite toggle |
| `entry/src/main/ets/pages/RestaurantDetailsPage.ets` | Cuisines, price level, opening hours |
| `entry/src/main/ets/pages/FavoritesPage.ets` | Saved restaurants with distance and remove |
| `entry/src/main/ets/utils/FavoritesStore.ets` | Favorites as a JSON array in preferences file `favorites_prefs` |
| `entry/src/main/ets/utils/LocationUtils.ets` | `calcDistance`, haversine in meters |
| `entry/src/main/resources/base/profile/route_map.json` | The four page routes |

## Before it runs

- Grant location at first launch. Until the first fix, the user position is 0,0 and the distances are wrong (thousands of kilometers).

## Data model

- Favorites store the whole `Restaurant` object, not only its ID; editing the hard-coded data does not update saved favorites.
- The `Restaurant` interface is repeated in `RestaurantPage`, `RestaurantDetailsPage`, `FavoritesPage` and `FavoritesStore`. Change all four together.
- `CategoryPage` titles must match `Restaurant.category` exactly; the list filters on that string.
- `isOpen` is a fixed value and is not computed from `openingHours`.
- `RestaurantPage` and `FavoritesPage` subscribe to `locationChange` in `onReady` and never unsubscribe.

## Build and run

1. Open the repository root in DevEco Studio 6.0 or later; the first sync runs `ohpm install`.
2. Signing: `signingConfigs` in `build-profile.json5` is empty on purpose. Use File > Project Structure > Signing Configs > Automatically generate signature.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default` with the DevEco command line tools.
4. Run on a watch or the emulator. Device setup: [Run on a Smart Wearable](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#5-run-on-a-smart-wearable).

## Conventions

- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS", in code, strings and docs.
- The first line of `README.md` is the catalog index note; keep it first.
- Pair every `geoLocationManager.on` with an `off` in new code.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) <year> Explore-In-HMOS`.
