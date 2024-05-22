The Aggregator plugin is a notification log -- collecting notifications from all other plugins into one place to reduce the number of times you need to switch between plugins. When supported, Aggregator can display extended information not visible in the source plugin or other modes of notification (ie. popup, voice).

TODO: Add Updated screenshot.

# Tips

*  Older plugins will have differing levels of content/support. Plugins need to be updated to support these new Observatory Core features (ie. setting additional fields on the notification that they send).
*  Several icons are used. Here's what they mean:
    *  System-level:
        *  🆕: System is undiscovered.
        *  💯: All bodies have been scanned (FSSAllBodiesFound event has fired).
        *  ⛽: System contains a scoopable star.
    * Body-level:
        *  ☀: Body is a star
            *  ⛽: Indicates the star is scoopable.
        *  🪐: Body is a gas giant
        *  🌏: Body is an earthlike
        *  🌑: Body is some other planet type (MR, HMC, RB, IB, WW, AW)
        *  💰: Body is high value (ELW, WW, AW or Terraformable)
        *  🌐: Body has been mapped
        *  🛬: Body is landable
        *  🧬: Body has biological signals (includes count)
        *  🌋: Body has geological signals (includes count)

# Changelog

## Release notes: v0.24.143.0119-beta - May 21, 2024

Initial release. It's quite functional. Note that bodies are grouped in order of appearance in system map (by body id internally).

I'm not super happy with the grid redraw flicker. I'm already working on a new UI for it but it's taking a while to get it right.
