# Explanation

By enabling this setting, new Tabs you'll favourite will ALL be saved as Org Tabs (when saved from the star icon).

By default, the new Tabs are always added at the end of your Tab list.

This settings is loosely related to the one to [skip the check of Salesforce Id](Skip-Check-SF-Id) because this one forces all new Tabs to be Org Tabs.

<!--
## GIF
-->

# Technicalities

## Implementation

This is all taken into account by the [favourite-manager script](../../tree/main/salesforce/favourite-manager.js) at the `addTab` function.

Before performing the call to the `TabContainer` class, the setting is checked and if enabled, saves the Tab as Org Tab; otherwise, if disabled, checks the setting related to the Salesforce Id.
