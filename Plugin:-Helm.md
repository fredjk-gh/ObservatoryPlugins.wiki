Provides information about your flight environment plus helpful notifications.

Helm v1.4 introduces a new card-based graphical user interface providing a wealth of information at a glance. The grid was replaced with a collapsible card flowed layout UI which is fully themeable and scalable. The card layout (position and expansion state) are saved between sessions.

The following cards are available:
* Commander: If you have multiple commanders, displays them all here and you can swap between them.
  * This card includes a UI "Mode" display. If you have selected a different commander or system from what the current game state is, this mode will show "Detached" and the icon on the button will become unlocked. This means game updates are NOT being reflected in the UI. This allows you to brows historical data without disruption. To switch back to game-current view, click the lock icon to lock it. The display will now show "Realtime" and keep up with changes in the game based on Journal data.
* System: Details about the current or recently visited systems for the selected commander. Provides Id64 data viewer, links to Spansh and Inara, distance to reference system, suppression zone information, star information (filterable to show only fuel stars). Selecting a system in the droplist that is not the current in-game system will automatically trigger "Detached" mode.
* Planet: Details about the planets in the currently viewed system. Includes "realtime" coordinates (updated every ~5s as provided by the game). There are additional details in tooltips (notably for the signal count icons). Selecting a different planet does NOT affect the UI mode.
* Route: Details and statistics about your current route. Future additions include creating routes via Spansh.
* Ship: Details about the selected commander's current ship including fuel and max jump (accounting for jet cone boost). More functionality to come.
* Cargo: Details about the selected commander's cargo inventory.
* Prospector: Details about recently prospected asteroids. The gem icon indicates the rock contains items of interest.
* Messages: General messages. Other plugins may send messages to this view.
* More cards and functionality are planned. Suggestions welcome!

New in v1.5.0: All cards can be popped out and made borderless and transparent.

Previous functionality that is still included and/or is improved:
* Remembers the last plotted destination for each commander. When the game is loaded, injects the last plotted destination for the detected commander into the system clipboard (because sometimes the game forgets after switching commanders).
* Provides low fuel warnings - in addition to pointing out scoopable stars in system.
    * It has a specific mode for neutron jumping: it calls out close by secondary stars to refuel from (at a configurable maximum distance).
    * Leverages Archivist data to ensure accuracy when revisiting a neutron system.
* Gives a heads-up about high gravity if you're approaching a body to land on it (configurable threshold) visually by way of icons and also with notifications when attempting to land.
* Tracks route progress and captures some miscellaneous session stats.
* Supports multiple commanders.
* Passive limpets warning indicator in the Prospectors card when you have mining gear equipped and undock from a station with no limpets in your cargo hold.
    * New in v1.5.0: The alert/notification from Prospector is now also included, and includes new options:
        * The notification can be completely disabled, leaving only the passive warning indicator.
        * There is a configurable threshold for the minimum number of mining modules that need to be equipped on a ship before this alert fires.
* Incomplete undiscovered system scan warning.

![Helm](https://github.com/user-attachments/assets/f239b215-3f7b-4621-9b4a-f56f84f0b419)

![The Cargo card popped out, borderless and transparent](https://github.com/user-attachments/assets/8ce7bbff-15ec-498e-ae4f-789e83beecdf)

![Commodity Picker window (opened from Settings)](https://github.com/user-attachments/assets/f83b10c1-c967-404a-b9e7-a66c5897babf)

![Revamped Settings window](https://github.com/user-attachments/assets/4522c37e-e934-489c-992e-e7542da4e9fe)

# Tips

There are tooltips for many things, please explore them!

# Changelog

## Release notes: v1.5.1.26332 - Nov 27, 2026

Minor bug fixes: Fix low fuel alert, route clearing at end of route.

## Release notes: v1.5.0.26296 - Oct 23, 2026

* Significant improvements to Cargo card: Now shows two tabs -- for Ship and SRV (multiple active SRVs are not supported).
* Prospectors card: considerably improved to have functionality on par with the Prospector plugin. Unfortunately, there is no Rhino-related data in the journal at this time, so this is still ship-based mining only. Oh, and it actually works now, too.
* Planet card: Added planetary Mining Signals display alongside bios, geos and rings.
* All cards can now be popped out, fluidly resized and made into transparent/borderless overlays (much like the FleetCommander timer window). These always reset back into the main display (ie. positions and state are NOT persisted as of yet). Right-click on the panel name to open the context menu to do this when popped out.
* Functionality ported from the Prospector plugin:
    * Limpet reminder notification -- with option in settings and configurable minimum mining module count. There also a passive "idiot light" type of alert on the Prospectors card.
    * Improved commodity picker for selecting which commodities to watch for candidate rings or bodies for. Notifications for rings vs. bodies can be independently controlled. The Cargo and Prospectors cards provide the visual functionality of Prospector. Not yet implemented: statistics or any kind of materials tracking.
* Reorganized settings window to better reflect new functionality groupings.
* Fixed: Tooltips. What a fun chore that was.
* Other bug fixes.

## Release notes: v1.4.0.26035-beta - Feb 3, 2026

New functionality
* Built-in auto-update checks.
* Complete New UI!
* Existing functionality still exists and/or has been improved.

Under the hood
* Extensive use of shared code included in the PluginCommon library.
* Support for new FSDs modules and mining gear for various alerts.
* Leverages Archivist system data sharing to populate the System and Planet cards. Also leverages Archivist for system coordinate lookup for setting a reference system.

## Release notes: v1.0.3.32704-beta - Nov 22, 2024

Minimal functional change here. Waiting for for more time and attention for a re-write.

* Support new features in ObsCore 1.0; notably About info.
* Signed by latest signing certificate.
* Updates for ObsCore 1.2 (in preview).

## Release Notes: v0.24.143.0120-beta - May 21, 2024

Initial release. Feedback welcomed!
