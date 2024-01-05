This simple plugin is an assistant for Carrier owners. Features:

*  Tracks carrier tritium levels
*  Tracks jump cooldowns and notifies you when you can schedule a new jump (taking into account the actual jump time provided by the game).

# Tips

* You need to interact with the carrier in some way (docking, opening carrier management, etc) for your carrier to be detected (looks for a CarrierStats event).
* As long as you don't restart Observatory Core, it will tell you when the jump cooldown has ended even with the game client closed.

# A bit of History

This has been a challenging plugin to write/maintain because FDev seems to break things regularly. I started implementing the plugin just before Update 9 dropped in Dec. 2021. Things were looking good, but then...

As of Odyssey Update 9 (Dec. 2021), the game stopped writing `CarrierJump` events to the journal file entirely (see https://issues.frontierstore.net/issue-detail/46996), resulting in degraded functionality (no jump cooldown timer) when jumping your carrier while not docked on it.

As of Odyssey Update 11 (Mar. 2022), the game stopped writing `StationName`/`StationType` properties to location events, further complicating matters. Implement more workarounds.

As of Odyssey Update 14 (May 2023), the game finally writing CarrierJump events again (although still not when docked). At some point, I noticed that the `RequestCarrierJump` event includes a time for the scheduled jump. Turns out using this is far more reliable than using the actual jump events to start the timer.

# Changelog

## Release notes: 0.24.005.1441-beta - Jan 5, 2024

Notable improvements to the cooldown timer so itworks even if the game client is closed after a jump is requested. The cooldown timer is far more reliable and accurate now.

## Release notes: 0.22.348.0241-beta - Dec 13, 2022

Update to .net 6.0 to support latest version of Observatory Core.

## Release notes: 0.0.92.1935-beta - April 2, 2022

Update 11 broke Fleet Commander which relied on `StationName`/`StationType` properties in Location events. This fixes it.

## Release notes: 0.0.30.1958-beta - January 30, 2022

Initial beta release.
