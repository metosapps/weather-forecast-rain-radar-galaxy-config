# Weather Forecast Rain Radar · Galaxy Store

Package `com.weather_forecast.accurate_live_weather` · Seller Content ID `000007227551`.
This file is consumed by release 2.5.0 (version code 4) and later. It is public and contains no credentials or purchase data.

Update `config.json` on `main` and increment `revision`. The app fetches settings at startup and when returning to the foreground, at most once per minute. It validates the package, store, schema and ad units, and falls back to cached or bundled settings when offline.

| Setting | Controls |
| --- | --- |
| `video.enabled` and `video.url` | Video button availability and HTTPS YouTube destination |
| `links` | Privacy, terms and support destinations |
| `vip` | Paywall headline and explanatory copy |
| `kill_switches.iap_enabled` | Starts of new purchases. Existing ownership and Restore remain available. |
| `kill_switches.ads_enabled` and `ads.production_approved` | Global ad eligibility |
| `ads.banner`, `ads.interstitial`, `ads.native`, `ads.app_open` | Per-format switch and unit ID under the publisher in the APK's App ID |
| `global.maintenance_mode` | Temporary gate with a retry and exit path |
| `android.galaxy_store.update_mode` | `none` or `force`, with a minimum version and the exact store destination |

Revision 2 enables the four supported placements using the owner-confirmed legacy AdMob account. The bundled configuration starts ads OFF until the app receives the GitHub configuration. The app enforces consent, VIP exclusion, foreground and purchase gates. Full-screen cooldown floors are 180 seconds for interstitials and 300 seconds for app-open ads. A cold restart applies changed ad IDs or an OFF→ON change after the configuration has fetched. The remote switches control app eligibility; production impressions remain subject to AdMob serving and device state.

The native AdMob App ID and the Samsung product allowlist belong to the signed release. Samsung supplies localized prices and ownership. Register `rainradar_vip_lifetime`, `rainradar_vip_monthly`, and `rainradar_vip_yearly` under this Content ID. Ownership verification, acknowledgement, and restore are handled by the app. The configuration cannot grant a purchase, replace an app ID, or update APK code.

For rollback, turn `kill_switches.ads_enabled` off, keep `kill_switches.iap_enabled` on, set `maintenance_mode` false and `update_mode` to `none`, and increment `revision`.
