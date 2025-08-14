# Explanation

By enabling this setting, the extension will not try to estimate if the current page contains an Id.

By default, the extension performs this check and if the page you chose to favourite appears to contain an Id, the Tab will be saved as an Org Tab; otherwise, it will be saved as a generic Tab.

<!--
## GIF
-->

# Technicalities

## Location

Based on [this source](https://www.fishofprey.com/2011/09/obscure-salesforce-object-key-prefixes.html), we create a `RegExp` in the [constants.js file](../../tree/main/constants.js) which is then used by the [`Tab class`](../../tree/main/tab.js) to test a given URL with the function `containsSalesforceId`.

## Implementation

The `containsSalesforceId` function is called after checking if this setting is disabled.
