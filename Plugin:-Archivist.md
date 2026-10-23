The Archivist plugin captures exploration related journals and stores them in a database for later re-use either by re-sending journal entries to other plugins or by allowing you to search/browse the journal entries yourself (pretty printed) and copy them out for other uses.

The themeable UI features a few panels 

*   A Status panel which displays the current system, commander and status about the data for the current system. There's a refresh button to get latest status.
*   A Messages area which shows messages about the plugins activities, error messages, etc.
*   A Search panel, detailed below.

The Search panel has a few basic search inputs (system name featuring auto-complete and commander filter selection, plus a re-run search button and a clear search button), a recent systems list and a tabbed search result area with 3 tabs:

*   Journals tab: The primary search result view. It has two list views which list on the left the journal events collected from the players journals and on the right, any journal events that have been synthesized via data from Spansh. There is a filter text input to filter these views (search for a particular event or body name, for example). 
    *   There are two buttons in the tool area at the right for re-running just the journal search and a button to fetch data from Spansh, synthesize journals and cache them (if they're complete).
    *   Right-click these lists for a pop-up menu to copy selected journal to the clipboard, view a selected entry (only enabled when exactly 1 journal entry is selected) or resend ALL entries via one of two methods:
        *   by Plugin Message: This is an Archivist specific inter-plugin message. Only plugins which understand this message will respond to it. As of v1.4.x release, only Aggregator and Helm support this message.
        *   by Core Journal Events: this allows ALL plugins to receive these journals but it may cause undesired data effects (ie. corruption, etc) or notification spam (particularly disruptive if you have voice notifications enabled). Use with caution. See the tips below for how to avoid notification spam and other ideas for how to use journal replay.
*   Notifications tab: Displays notifications captured from all plugins. These are not displayed in multiline format, but can be copy & pasted into other destinations. For best results, resend journal events from the Journals tab first, then resend the notifications via the tool button to the right to re-hydrate Aggregator (as of version 1.4.x of these plugins, only Aggregator supports this inter-plugin message).
    *   You can filter the notifications by typing in the text filter input.
    *   I plan to add a more advanced notification search function in a dedicated pop-out window in a future version.
*   Address Cache tab: Archivist aggressively captures any star system coordinates it can find and stores them. It does not reset this cache if you run read-all (because many transient sources like NavRoutes cannot be re-read). So this cache may include systems you've never visited. If there is an address cache hit, you will be able to view the system ID and coordinates in the main panel (there is a convenient button to copy the coordinates as well). There are several tool buttons at the right:
    *   id64 button: This opens a window with data decoded from the system Id64.
    *   Search EdGIS button: Enabled if the system is not already cached. Makes a request to the EdGIS service to look up the coordinates. Keep an eye on the Messages area for messages -- it will report there if it is not successful or not found.
    *   Save button: If a result is found via EdGIS, the Save button becomes enabled and you can add the coordinates to your local cache.
    *   Spansh button: If a result is found via EdGIS, the Spansh button also becomes enabled and you can request the system data from Spansh and synthesize journal events for the system and cache them (if they form a complete system scan). Here, again, watch the messages area for any 

Multiple commanders are supported.

Journals tab:
![JournalsTab](https://github.com/user-attachments/assets/13aeef66-6bc4-45e9-a460-3cd455f128f4)

Notifications tab:
![NotificationsTab](https://github.com/user-attachments/assets/77e77ed7-9871-49e2-983c-160ccf734ed4)

Address Cache tab with Id64 Viewer:
![AddressCacheTab](https://github.com/user-attachments/assets/0c55296c-a588-4e71-83fa-219e5be1a865)

Json viewer (features an independent text scaling control):
![JsonViewer](https://github.com/user-attachments/assets/7076d626-932c-43be-9359-779f865232c9)

## Settings

Plugin Interop:
*   Share data for known systems: controls if Archivist sends records for known systems via the plugin message bus to plugins who may want to re-hydrate data from these records or via Journal events to all plugins (method determined by a setting).
*   Auto-fetch data for "well-known" bubble systems from Spansh: In systems which are very close to the core systems with a power presence or a navigation beacon, data is auto-fetched from Spansh, journals are synthesized from the Spansh data and shared via plugin message or Journal events (if enabled, method determined by a setting).

UI:
*   Json viewer font size: Specifies the default size of the font used in the viewer.

Updates:
*   Enable Automatic Updates: Recommended that this be enabled to keep your plugin up-to-date.
*   Enable Beta versions: Allows downloading preview releases -- they may have bugs, but you'll get features faster. If you find issues, please report via the Observatory Core discord or an issue here on GitHub.

## Tips

*   Resending records via journal events can have undesired side-effects; use with caution. It can spawn dozens of notifications and mess up stored data for other plugins. I recommend disabling (using the checkboxes in Core's plugin list) any plugins you don't want results from and maybe even disabling notifications. You may have to re-read all to fix things after resending records. For example, StatScanner may tally an additional undiscovered system if you replay the journal events for an undiscovered system. Your mileage may vary.
    *   Resending journal events via Core with Explorer still enabled is a great way of testing and debugging Custom Criteria! I recommend finding 2 or more systems to test with and cycling between them to simulate travel from one system to another.

# Changelog

## Release notes: v1.5.0.26296 (beta) - Oct 23, 2026

* UI fixes.
* Performance improvements around journal replay (now done on a worker thread, not the UI thread). This caused awful slow repaints in other plugins, notably Aggregator.
* Experimental auto-sharing via journal events (use with caution, but the idea here is in the bubble there are no journals generated because the systems are well known unless you explicitly scan a beacon or FSS; this option synthesizes journals from Spansh and replays them via the journal to generate events from all plugins).
* Enable caching and searching of synthesized journal data from unvisited systems (largely for testing plugins and custom criteria).
* Other bug fixes.

## Release notes: v1.4.0.26035-beta - Feb 3, 2026

After installing, please run Read All for best results!

New functionality
* Built-in auto-update checks.
* Archivist also captures notifications and caches them. These can be resent to Aggregator on-demand or automatically with shared system data. There is also a new tab in the UI to look up cached notifications. Coming soon: Advanced Notification search.
* Provides a position cache that does NOT get cleared with read-all that allows collection of positions of systems you've not visited yet (including systems in routes). You can look up and save positions via the EDGIS service. This cache can be populated by or queried by other plugins. There's also a tab in the UI to look up cached positions.
* When you arrive in a system if you've visited it before, any cached data for the system will be shared. This is useful since the game does not re-send this information, resulting in empty content in many plugins.
  * If the new system is detected to be a "core" system with power presence or a NavBeacon, you can optionally auto-fetch data from Spansh, cache it and share that data (if enabled). Note that while this provides the data to some of my plugins (notably Aggregator and Helm), not all plugins USE this data. As such, Aggregator may appear empty because there are no notifications raised. For example, Explorer does not listen to plugin messages, and thus will not generate any output. You could manually replay the journals to trigger this, however this may spam notifications.
* Id64 data viewer for any search result.

Under the hood
* Extensive use of shared code included in the PluginCommon library.
* All icons migrated to PluginCommon and image quality improved.

## Release notes: v1.0.3.32704-beta - Nov 22, 2024

* Avoid ingesting duplicate records by tracking when we are resending records.
* De-duplicate new entries in the recent systems list.
* Show the current commander above the recent systems list.
* Fix incorrect lookup key which caused revisits to overwrite original visit.
* Remove settings cog from UI.
* Fix theming of icon buttons.
* Updates for ObsCore 1.2 (in preview).

## Release notes: v1.0.0.30804-beta - November 3, 2024

Some refinement and bug fixes, UI improvements including new icon-based buttons and tooltips and recent system list. This also detects a cancelled read-all and warns of incomplete data. Read all performance has also been improved significantly.

**Requires read-all after installation.**

## Release Notes: v0.24.143.0119-beta - May 21, 2024

Initial release. This plugin includes:
* Support for multiple commanders.
* A UI to view new records as they arrive (pretty printed) with a pop-out viewer window and a search functionality to find entries for a previously visited system, with filtering options to help narrow down the results.
* Experimental support for resending records from search results to all enabled plugins.

**Requires running a "Read All" to backfill the database after installation!**
