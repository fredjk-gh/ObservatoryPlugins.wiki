Provides information about your flight environment plus helpful notifications.

Helm v1.4 introduces a new card-based graphical user interface providing a wealth of information at a glance. The grid was replaced with a collapsible card flowed layout UI which is fully themeable and scalable. The card layout (position and expansion state) are saved between sessions.

The following cards are available:
* Commander: If you have multiple commanders, displays them all here and you can swap between them.
  * This card includes a UI "Mode" display. If you have selected a different commander or system from what the current game state is, this mode will show "Detached" and the icon on the button will become unlocked. This means game updates are NOT being reflected in the UI. This allows you to brows historical data without disruption. To switch back to game-current view, click the lock icon to lock it. The display will now show "Realtime" and keep up with changes in the game based on Journal data.
* System: Details about the current or recently visited systems for the selected commander. Provides Id64 data viewer, links to Spansh and Inara, distance to reference system, suppression zone information, star information (filterable to show only fuel stars). Selecting a system in the droplist that is not the current in-game system will automatically trigger "Detached" mode.
* Planet: Details about the planets in the currently viewed system. Includes "realtime" coordinates (updated every ~5s as provided by the game). There are additional details in tooltips (notably for the signal count icons). Selecting a different planet does NOT affect the UI mode.
* Route: Details and statistics about your current route. Planned additions include creating routes via Spansh.
* Ship: Details about the selected commander's current ship including fuel and max jump (accounting for jet cone boost). More functionality to come.
* Cargo: Details about the selected commander's cargo inventory.
* Prospector: Details about recently prospected asteroids.
* Messages: General messages. Other plugins may send messages to this view.
* More cards and functionality are planned. Suggestions welcome!

Previous functionality that is still included and/or is improved:
* Remembers the last plotted destination for each commander. When the game is loaded, injects the last plotted destination for the detected commander into the system clipboard (because sometimes the game forgets after switching commanders).
* Provides low fuel warnings - in addition to pointing out scoopable stars in system.
   * It has a specific mode for neutron jumping: it calls out close by secondary stars to refuel from (at a configurable maximum distance).
   * Leverages Archivist data to ensure accuracy when revisiting a neutron system.
* Gives a heads-up about high gravity if you're approaching a body to land on it (configurable threshold) visually by way of icons and also with notifications when attempting to land.
* Tracks route progress and captures some miscellaneous session stats.
* Supports multiple commanders.
* Limpets reminder when you have mining gear equipped and leave.
* Incomplete undiscovered system scan warning.

![Helm](https://github.com/user-attachments/assets/f8a92240-69c3-4579-bb0c-5dd9b6e60ff0)

# Tips

There are tooltips for many things.

# Changelog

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
