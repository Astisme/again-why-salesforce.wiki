# Explanation

By enabling this setting, new Tabs you'll favourite will be placed at the beginning of your Tab list; you'll reach them easily and have them right under your nose (especially if you have many Tabs saved!)

By default, the new Tabs are always added at the end of your Tab list.

<!--
## GIF
-->

# Technicalities

## Implementation

This is all taken into account by the [TabContainer class](../../tree/main/tabContainer.js) at the `addTab` function. Sending the paramether `addInFront = true` makes the function use `unshift` instead of `push`.
