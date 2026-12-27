# whichprogram for Sine

Right-click a tab and open **whichprogram: Check for an affiliate program**. The submenu shows the result for that tab, even if a different tab is active. The menu is available in English and German.

| Result | Meaning |
| --- | --- |
| Affiliate program found | At least one listed program is active or accepts applications. |
| Program paused | The listed program is paused. |
| Program closed | The listed program is closed. |
| Program status unknown | There is a listing, but its status is unclear. |
| No entry in the catalog | There is no matching domain in this snapshot. The site may still have an affiliate program. |
| Website unavailable | The tab has no usable HTTP or HTTPS address. |

## Installation

This is a JavaScript mod for the independent [Sine](https://github.com/CosmoCreeper/Sine) manager in Zen, Floorp, LibreWolf, Waterfox and Firefox. Browser scripts run with elevated privileges. Review the script and the manager before installing. When available in the Sine marketplace, search for whichprogram there and install the mod. A repository added as a custom source can leave the script disabled under the default security settings. Keep those protections in place. You can disable or remove the mod in Sine.

## Privacy and coverage

The script reads the tab's scheme and hostname when you open the submenu. It processes no page content, makes no network requests and saves no browsing history. The result is cleared when you close the submenu. Sine manages the installation and updates separately.

Version 1.0.3 contains 7,743 domain and status pairs from the whichprogram catalog dated 24 December 2026. A hosted subdomain such as a shop on myshopify.com does not inherit the platform's affiliate status. Install a new version to refresh the snapshot.

We tested the menu and the unload handler offline with Sine 2.3.3 in isolated macOS profiles. The tests covered Zen 1.28b, Floorp 12.21.6, LibreWolf 162.0.1, Waterfox 153.9.0 and Firefox 162.0.2. The Waterfox display test used the browser’s own context menu. The mod is independent of these browsers and Sine.
