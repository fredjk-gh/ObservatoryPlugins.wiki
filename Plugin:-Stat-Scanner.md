Stat Scanner is your own personal record book of personal bests but can also compares your discoveries against one of two sets of galactic records provided by edastro.com:

*  Proc-Gen only galactic records -- no hand-placed objects are included as many of those have unbeatable records
*  All galactic records -- including hand-placed objects.

In addition to many of the biggest, smallest, fastest and slowest objects you've found, you can also track the number of undiscovered systems you have visited, how many regions you've visited, track codex discoveries by region and category, track how many Odyssey bios you've found in a single system or single body, and more. And more things are being added all the time.

New personal bests can be notified (and if a single body triggers more than a configurable number; default is 3, only 1 notification is generated and details shown in the grid).

I have plans to overhaul this plugin with a nicer UI.

# Tips

*  Changing most settings requires a read-all to take effect to re-generate the content stored in the plugins' internal database. If something didn't work, click `Read All` and see if it fixes it.
*  When launching Observatory Core, it displays a summary of all your personal bests to date.
*  After updating the plugin, you should:
   *  Review new settings, make adjustments.
   *  Run `Read All`.

# Settings Explained

There are a lot of Settings. Take a look at recommended settings (as of v1.4):
![Settings](https://github.com/user-attachments/assets/b7161af7-0526-4638-9f31-251406dff99e)

## General
*  Records file usage: EDAstro provides a standard "everything" galactic records file AND a proc-gen only records file (Thanks to Cmdr Ovidius for creating the proc-gen file for this plugin!). The proc-gen only file does not contain hand-placed objects -- many of which hold unbreakable records. This makes finding records a fairer (and more fun) game. These record files are updated at most once per week at startup. There are 3 options for how the plugin handles records:
   *  Ignore proc-gen: Hardcore mode! Only look for new galactic records including un-beatable hand-placed objects.
   *  Only use proc-gen records: Compare proc-gen bodies to proc-gen records. But if you visit a hand-place galactic record, mention it.
   *  Use both: Proc-gen objects will be compared against both sets of records. Non-proc-gen objects will be compared against only Galactic records.
*  Only consider 1st discovered objects: If it's already discovered? Who cares about it! Only check records for stuff you found first!
*  Track personal bests, Tallies and new Codex Entries: If you only want to compare against galactic records, leave this off. But you're missing out on most of the fun.
*  Show ALL results after a read-all: NOTE that this can have significant performance impacts if you're a long time Commander. Enable this to see the progression of personal bests as you explored. However, it always uses the latest records, so it won't accurately indicate all things that were records, tied records or near records *at the time* due to better records being set since.


## Notifications
*  Notify [X]: Select what notifications you want to receive.
   *  Note: Region Codex entries and Tallies can get noisy, so these default to off. However, see the next option...
*  Silently notify: If notifications are disabled for anything above, this will silently notify to anything listening (non-vocal, non-popup notification -- plugin only notification listeners, for example Aggregator or Archivist).

## Tuning

*  Near Maximum/Minimum record threshold %
   *   These two settings control how the "near galactic record" behavior works. The plugin will inform you if you are within X% of a record based on these settings. In both cases, setting the value to 0 will disable the feature.
   *   Maximum threshold % can be: 0 .. 10, increments of 1
   *   Minimum threshold % can be: 0 .. 20, increments of 1
   *   WARNING: Setting these values to non-zero values can generate a lot of hits! Start with 1 and see what you think before cranking it way up.
*  Maximum personal best notifications per body: If a single body generates more than the configured number of notifications, only a single notification is generated although the details are still written to the grid. Minimum: 0, maximum: 20; default: 3.
*  Common record tie frequency control: 
   *   You might be able to tie a record. Some records are more likely to be tied (ie. it's a game-level maximum) and as a result, those records could trigger very frequently. However, EDAstro's data includes the # of objects known to have this maximum value -- so if there's more than X objects tied for this record, it's not really interesting, so we don't mention it.
   *   Values can range from 1,000 .. 100,000. Lower values means less noise -- and you are only told about rarer, more interesting ties.

*  All remaining Records, Personal bests/tallies options:
  *  Check/Tally/Track [X]: Select what records, tallies, and personal bests you want to track. Details in the next section.

# Records, etc.
The initial release of the plugin watches records for the following variables/attributes and body classes (as applicable):

Planets and Stars:

*   Surface Temperature
*   Orbital Eccentricity (where applicable)
*   Orbital Period
*   Rotational Period
*   **New in v1.4.x**! Semi-major axis records (by request)

Planets:

*   Planet Mass
*   Planet Radius
*   Surface Gravity
*   Surface Pressure
*   Odyssey bio count
*   **New in v1.0.4.25357**! Similarity score for ELWs
    *   Estimates how similar an ELW is to Earth and Mars by measuring differences between various properties. Visiting Earth will result in an Earth similarity score of 0 (no differences). Visiting Mars will result in a Mars similarity score of 0. This works best if you are using ProcGen records (otherwise visiting Sol will pin this to 0). This is complemented with the Custom Criteria in the [forum thread](https://forums.frontier.co.uk/threads/how-close-to-earth-is-your-elw-a-scoring-method.354719/post-10491190) and find the latest similarity score custom criteria [here](https://forums.frontier.co.uk/threads/how-close-to-earth-is-your-elw-a-scoring-method.354719/post-10491979).

Stars:

*   Star Mass
*   Star Radius

Rings:
*   Ring Density
*   Ring Mass
*   Ring Outer Radius
*   Ring Width

Misc (Region and System misc):

*   Codex confirmations per category
*   Regions visited tally
*   Max bodies count
*   Odyssey bio count
*   Undiscovered tally

Do you have suggestions for something else? File an issue to suggest it.

# Changelog

## Release notes: v1.4.0.26035 - Feb 3, 2026

New functionality
* Built-in auto-update checks.
* New records:
  * Earth/Mars similarity score record
  * Semi-Major Axis record (by request)
* Output a summary of current commander's personal bests at startup.

Under the hood
*  Extensive use of shared code included in the PluginCommon library.
*  Fix a couple interesting bugs resulting in a corrupted/unusable database.
*  Improvements to database error handling.
*  Code refactoring and value formatting improvements.

## Release notes: v1.5.0.26296 (beta) - Oct 23, 2026

This release includes mostly just minor bug fixes.

## Release notes: v1.0.4.25357 - Dec 23, 2025

Minor update to fix loading issues in ObsCore 1.4.x.

Also add a new Earth/Mars similarity score record (enabled by a setting). Read-all recommended after enabling.

## Release notes: v1.0.3.32704 - Nov 22, 2024

* Now tracks date/time of when a record/personal best is set.
* UI performance improvements, display string fixes, misc bugfixes.
* Improve read-all performance.
* Uses new signing cert.
* Support for ObsCore 1.0 features; notably About info and BatchCancelled event..
* Updates for ObsCore 1.2 (in preview).

## Release notes: v0.24.143.0120-beta

Stability improvements, bug fixes, implement notifications, utilize new Observatory Core features including settings page overhaul, and a slew of other refinements. Multi-commander aware.

**Recommend running a "Read All" after updating.**

## Release notes: v0.23.165.2200-beta

Bugfixes to address errors thrown by older Journal entries (see https://github.com/fredjk-gh/ObservatoryPlugins/issues/2).
If you were affected by these errors, you will want to perform a read-all to ensure the scans that previously errored out are processed.

## Release notes: v0.23.62.319-beta

By request: Added an option to disable personal best tracking. After enabling the setting, run a read-all.

And a bug-fix to the visited galactic regions record.

## Release notes: v0.23.59.549-beta

Major update/overhaul. Be sure to check settings to enable new records, fetch new record files from edastro.com and finally do a read-all after installing this update!

New features:
*   Allows comparison against proc-gen only systems (because many hand-placed systems have records that can never be beaten).
    This feature is backed by a new ProcGen-only records file provided specifically for this feature by EDAstro.com (thanks Orvidius!).
    On first launch, this new file will be automatically fetched.  If you've used the plugin before, you'll need to manually enable it.
*   Extending the above, there is also a new option to only compare your first discoveries against either personal bests or galactic records (either variant).
    If you're interested, enable this in settings.
*   On launch, displays a few rows with stats/data about the records being tracked.
*   Personal bests: For each galactic (or proc gen) record, it now also tracks the best you have seen in your travels. There are also
    a few new personal best only records as a result. See below.
*   The output has been updated and the units column split out from the value for better analysis outside of Observatory Core.
    In the next release of Observatory Core, there will be a new Tab Separated value export that will make such analysis even easier.

New records:
*   Rotational period [stars, planets]
*   Ring records (by ring type): Outer radius, Width, mass and density.
*   [Personal best] System Body Count
*   [Personal best] Odyssey bio count (either system total or body total)
*   [Personal best] Counter of regions visited
*   [Personal best] Counter of newly confirmed codex entries per category per region
    *   This one is noisy and defaults to off for now. I may make this not per-region in the future. Your feedback welcomed.

Of course, with an update this size, there are several bugfixes and tweaks included.

## Release notes: v0.23.46.717-beta

Fix number parsing errors in locales which use ',' for decimal separator.

The galactic records is written using US formatting, notably, using a period for decimal separator, not a comma. Attempting to import these values using a locale which uses a comma as decimal separator (ie. de or ru) causes lots of errors to be written to the crash log on startup.

This change forces US locale when parsing the galactic records file.

## Release notes: v0.23.46.610-beta

Added a "First Discoveries only" option which shows only first discovered entries plus visited known record holders.

Also added some error handling better deal with parsing errors (likely due to locale) that I need to better understand. This *should* prevent start-up crashes.

Plus a bunch of refactoring and internal improvements.

## Release notes: v0.23.44.439-beta - February 13, 2023

Initial release.

This plugin monitors your discoveries to see if your discovery is near, tied with or better than a known record. Record data is sourced from edastro.com and updated ~weekly. Note that the plugin suggests "potential new record" because there are plenty of reasons why it's not guaranteed to be, including rounding and/or data errors, other data that has turned in since the last time the galactic records were updated -- this does NOT guarantee you an ESDM record badge. But I wish you good luck, none-the-less.
