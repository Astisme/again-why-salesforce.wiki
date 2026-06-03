# Explanation

By enabling this setting, new Tabs you'll favourite will be placed at the beginning of your Tab list; you'll reach them easily and have them right under your nose (especially if you have many Tabs saved!)

By default, the new Tabs are always added at the end of your Tab list.

If you have pinned Tabs, new Tabs are added after the pinned list, not before it.

<!--
## GIF
-->

# Technicalities

## Implementation

This is all taken into account by the [TabContainer class](https://github.com/Astisme/again-why-salesforce/blob/main/src/core/tabContainer.js) at the `addTab` function. Sending the parameter `addInFront = true` makes the function insert the Tab after the pinned Tabs instead of pushing it to the end.
