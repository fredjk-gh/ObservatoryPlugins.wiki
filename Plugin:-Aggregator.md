The Aggregator plugin is a notification log -- collecting notifications from all other plugins into one place to reduce the number of times you need to switch between plugins. When supported, Aggregator can display extended information not visible in the source plugin or other modes of notification (ie. popup, voice).

As of August 31, 2024, I'm working on an UI overhaul which will use a DataGridView (vs. a basic ListView) to display data. Here's a sneak peek:

![image](https://github.com/user-attachments/assets/7a0abf92-dea4-4ffe-862d-5748d7f419fa)

The ✅ column is an interest tracking feature. Click the 🔍 to mark something as interested and it becomes an empty checkbox. When you've visited the body, click the empty checkbox to make it a checked checkbox -- so you don't forget to visit anything as you explore.

The Sender column has buttons for non-empty values. Clicking on the name of another plugin will send you to that plugin.

Coming soon!

# Tips

*  Older versions of plugins will have differing levels of content/support until they are updated. Plugins need to be updated to support these new Observatory Core features (ie. setting additional fields on the notification that they send).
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
