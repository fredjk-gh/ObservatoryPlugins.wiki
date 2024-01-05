Thanks for your interest in these plugins.

These plugins are intended for use with [Xjph/ObservatoryCore](https://github.com/Xjph/ObservatoryCore), a helper app for the video game [Elite Dangerous](https://www.elitedangerous.com/). You may also be interested in Matt G's [suite of plugins](https://edjp.colacube.net/observatory).

The sections below give a brief summary of each plugin. Take a look at each plugin's details page for more detail, tips, troubleshooting and changelog. If you have ideas for any plugin, please file an issue.

# Installation

Each download is an `.eop` file.

*  If you installed Observatory Core via the installer, just close Observatory Core and double click the `.eop` file. Observatory Core will launch, and unpack the plugin (and any dependencies) for you. If you have more than one plugin to install, close Observatory Core and repeat.
*  If you installed Observatory Core via a `.zip` package, simply copy the `.eop` file(s) into the `.\plugins` sub-folder of your installation location and re-launch Observatory Core.

# AutoUpdater

This plugin keeps all plugins listed here (including itself) up-to-date after installation. After a release of an installed plugin is posted to GitHub, it will download the updated versions so it can be used after ObservatoryCore is restarted.

After installation, be sure to enable the plugin and configure any other options you wish.

NOTE: To enable auto-updating any plugin listed as "Beta", below, you will need to enable the "Use beta versions" option.

*  Status: Released
*  Download latest: [ObservatoryPluginAutoUpdater-v0.24.005.1933.eop](https://github.com/fredjk-gh/ObservatoryPlugins/releases/download/v0.24.005.1933/ObservatoryPluginAutoUpdater-v0.24.005.1933.eop) (Jan 5, 2024)
*  [Details / Changelog](https://github.com/fredjk-gh/ObservatoryPlugins/wiki/Plugin:-AutoUpdater)

# Aggregator

*  Status: Unreleased
*  Download latest: (none)
*  [Details / Changelog](https://github.com/fredjk-gh/ObservatoryPlugins/wiki/Plugin:-Aggregator)

The Aggregator plugin is a notification log -- collecting notifications from all other plugins into one place to reduce the number of times you need to switch between plugins. This plugin is un-released because it's full functionality depends on as-yet unreleased features in Observatory Core.

# Fleet Commander

*  Status: Beta
*  Download latest: [ObservatoryFleetCommander.0.22.348.0241-beta.eop](https://github.com/fredjk-gh/ObservatoryPlugins/releases/download/0.22.348.0241-beta/ObservatoryFleetCommander.0.22.348.0241-beta.eop) (Dec 13, 2022)
*  [Details / Changelog](https://github.com/fredjk-gh/ObservatoryPlugins/wiki/Plugin:-Fleet-Commander)

This simple plugin is an assistant for Carrier owners. Features:

*  Tracks carrier tritium levels
*  Tracks jump cooldowns and notifies you when you can schedule a new jump

# Helm

*  Status: Unreleased
*  Download latest: (none)
*  [Details / Changelog](https://github.com/fredjk-gh/ObservatoryPlugins/wiki/Plugin:-Helm)

Provides a few insights about your flight environment:

*  Provides low fuel warnings - in addition to pointing out scoopable stars in system.
   *  It has a specific mode for neutron jumping: it calls out close by secondary stars to refuel from (at a configurable maximum distance).
*  Provides a heads-up about high gravity if you're approaching a body to land on it.
*  Provides some other miscellaneous per-session stats.

This is un-released yet as it pairs nicely with Aggregator and could use a few more features. Furthermore, it benefits from as-yet unreleased features in Observatory Core.

# Prospector

*  Status: Beta
*  Download latest: [ObservatoryProspectorBasic.0.22.348.0223-beta.eop](https://github.com/fredjk-gh/ObservatoryPlugins/releases/download/0.22.348.0241-beta/ObservatoryProspectorBasic.0.22.348.0223-beta.eop) (Dec. 13, 2022)
*  [Details / Changelog](https://github.com/fredjk-gh/ObservatoryPlugins/wiki/Plugin:-Prospector)

This is an end-to-end miner's assistant. You tell it what you're interested in mining and it does a lot of the rest. For example:

*  It will call out mineable rings when you FSS a body.
*  When you DSS a ring, it will tell you if any hotspots of interest are found (which you normally have to look navigation panel or point your ship at every spot to see).
*  When you launch a prospector, it will tell you either there's nothing of interest or tell you it's a good rock (based on a configurable threshold for laser mining or if a core of interest is found).
*  It also provides a static display of the content of your cargo hold (limpets vs. paydirt).

# Stat Scanner

*  Status: Beta
*  Download latest: [ObservatoryStatScanner-0.23.165.2200-beta.eop](https://github.com/fredjk-gh/ObservatoryPlugins/releases/download/0.23.165.2200-beta/ObservatoryStatScanner-0.23.165.2200-beta.eop) (June 14, 2023)
*  [Details / Changelog](https://github.com/fredjk-gh/ObservatoryPlugins/wiki/Plugin:-Stat-Scanner)

Stat Scanner is your own personal record book of personal bests but can also compares your discoveries against one of two sets of galactic records provided by edastro.com:
*  Proc-Gen only galactic records -- no hand-placed objects are included as many of those have unbeatable records
*  All galactic records -- includes hand-placed objects.

In addition to many of the biggest, smallest, fastest and slowest objects you've found, you can also track the number of undiscovered systems you have visited, how many regions you've visited, track codex discoveries by region and category, track how many Odyssey bios you've found in a single system or single body, and more. And more things are being added all the time.
