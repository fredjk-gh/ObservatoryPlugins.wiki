The Aggregator plugin is a notification log -- collecting notifications from all other plugins into one place to reduce the number of times you need to switch between plugins. When supported, Aggregator can display extended information not visible in the source plugin or other modes of notification (ie. popup, voice).

![Screenshot](https://github.com/user-attachments/assets/83aadfa1-daf6-4c3b-826c-46090af95ba2)

Features include:
*   A DataGridView-based UI grouped by body with a summary row showing key values for each body. Notifications associated with each body are grouped below the body summary row. Body summaries with no associated notifications can be hidden (default). Hover over the icons in the system and body summary rows to see an explanation of what they mean. Stars, planets, rings and barycentres can all have summary rows and grouped notifications.
    *   &gt;= 1.5: Added Planetary mining location signal count the body summary icons.
*   The font size is scalable (larger or smaller relative to the app default application font size).
*   Functions as an "interest tracking" checklist; details below.
*   A "jump to plugin" feature -- Click on the plugin name in the "Sender" column to focus the plugin which generated the notification.
*   Supports multiple commanders.
*   Natively themeable. Icons are also fully themeable (where applicable) and platform independent (meaning they should look the same on Windows and Linux).
*   Auto or manual column sizing mode (>= 1.0.4) which remembers the size and order of grid columns.
*   &gt;= 1.4: Integrates with the in-system routing function in Matt G's Evaluator plugin.
*   &gt;= 1.4: Supports data provided by my [Archivist](https://github.com/fredjk-gh/ObservatoryPlugins/wiki/Plugin:-Archivist) plugin which allows more accurate pre-filling on launch, and viewing of long previously visited system information and auto-loading of data for systems in the bubble.
*   A toolbar with commonly accessed tools including:
    *   A button to open the plugin's About window.
    *   &gt;= 1.4: Font size adjustment buttons (which adjust the saved setting and dynamically scales the view).
    *   &gt;= 1.4: A visibility toggle to show or hide summary rows for bodies with no notifications.
    *   A button to open settings.

The "Interest Tracking" column allows you to mark notifications with intent to visit.
*   While FSSing the system, target a body to mark it as interesting. Alternatively, you can manually click the 🔍 icon to mark something as interesting. When marked, the column displays an empty checkbox icon (denoting it as something to do).
*   When you've either DSSed or landed on a marked body, the empty checkbox will automatically be checked (✅). Alternatively, click the empty checkbox to check it. Note that this marked completed state is not persisted (but may be re-applied when the app starts up for the current system).
*   In any state, right-clicking the column will reset to the default state (🔍). Clicking on an already completed item will also cycle back to the initial state.

# Tips

*  Older versions of other plugins may not support all available features (for example grouping with other notifications for the same body or the jump-to-plugin feature). For the best experience, keep your plugins up-to-date!
*  Several icons are used. Here's what they mean (and you can hover them in app to get a tooltip with details):
    *  System-level:
        *  🆕: System is undiscovered. (This is based on the primary star discovery state. Other bodies may differ.)
        *  💯: All bodies have been scanned (FSSAllBodiesFound event has fired).
        *  ⛽: System contains a scoopable star.
    * Body-level:
        *  ☀: Body is a star
            *  ⛽: Indicates the star is scoopable.
        *  🪐: Body is a gas giant
        *  🌏: Body is an earthlike
        *  🌑: Body is some other planet type (MR, HMC, RB, IB, WW, AW)
        *  🆕: Body is undiscovered. This may be true some bodies even if the primary star is discovered.
        *  💰: Body is high value (ELW, WW, AW or Terraformable)
        *  🌐: Body has been mapped by the current commander
        *  🛬: Body is landable
        *  🧬: Body has biological signals (includes count)
        *  🌋: Body has geological signals (includes count)
        *  💎: Body has Planetary mining locations (includes count)

# Changelog

## Release notes: v1.5.1.26332 - Nov 27, 2026

Minor bugfix to correctly display planetary mining locations if you've visited the system prior to the Rhino release.

## Release notes: v1.5.0.26296 - Oct 23, 2026

* Add support for Planetary Mining signals.
* Rendering performance improvements.
* Fixed setting regression due to missing saves.
* Other bug fixes.

## Release notes: v1.4.0.26035 (beta) - Feb 3, 2026

New functionality
* Built-in auto-update checks.
* Support for cached journals and notifications provided by Archivist. This facilitates:
  * Essentially full "rehydration" when restarting the app or revisiting a system you've already visited.
  * Data is Auto-populated by Archivist for bubbles in the system which have Nav Beacons. No need to actually visit the Nav Beacon (unless, of course, you want to resolve unidentified signal sources, for example).
  * Revisit the output of a previous system by sharing cached content from Archivist manually.
* Updated integration between the Interest tracking checklist and Matt G's Evaluator: When you target a body (notably during FSS), it asks Evaluator to include it in the in-system route.
* Rings and Barycentres are now first class items in the grid.

Improvements
* Throttled grid repaints for improved app performance.
* UI looks much better everywhere, notably on non-Windows operating systems which do not have the Segoe UI font family. The previous version relied quite heavily on the Emoji provided by that font, and not having that font resulted in a considerably degraded experience.
  * Full themeability with the rest of Observatory is maintained with this conversion to image-based visuals.
* Adjust zoom from the toolbar; no need to open settings. Toolbar also includes a button to toggle visibility of body summary rows with no associated notifications.
* Body Summary rows for stars now includes the star age.
* Body-level NEW icons (for spotting those juicy undiscovered high value bodies in previously visited systems).

Under the hood
* Extensive use of shared code included in the PluginCommon library for improved consistency across plugins and less duplicated code.
* A number of bug fixes and lots of code refactoring.
* Packaged using the new Observatory plugin package format.

## Release notes: v1.0.4.25046 - Feb 15, 2025

New feature: new manual column sizing mode (by request). Manual column sizes and column ordering (in either mode) are now saved and restored.

Other changes:
*   Improvements to handling barycenters and mislabeling things as "Primary Star" (especially when scanning nav beacons in core systems where body names do not contain the system name as a substring, ie. Sol).
*   Improvements to updating ship names in the grid.
*   Minor versioning adjustments.

## Release notes: v1.0.3.32704 - Nov 22, 2024

Super minor changes only:

* Ensure ships are tracked per commander. Detect ship name changes when explicitly renamed.
* Updates for ObsCore 1.2 (in preview).

## Release notes: v1.0.2.30804 - November 3, 2024

This update includes improved ship-tracking logic (persisted over application restarts), add auto-marking when body targeted option and functionality. Notifications for specific bodies with non-body titles but no extended details are shifted right one column to align nicely. Better handling of multi-line notifications and now sizes to fit available space (with line wrapping in some columns).

## Release notes: v1.0.1.27202 - September 27, 2024

Re-issue with updated code-signing certificate.

## Release notes: v1.0.0.27102 - September 26, 2024

Initial stable release with full support for the new UI features of Observatory Core 1.0!

## Release notes: v0.24.143.0119-beta - May 21, 2024

Initial release. It's quite functional. Note that bodies are grouped in order of appearance in system map (by body id internally).

I'm not super happy with the grid redraw flicker. I'm already working on a new UI for it but it's taking a while to get it right.
