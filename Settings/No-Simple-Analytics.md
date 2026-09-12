# Explanation

By enabling this setting, you won't appear in the daily active user counts.
We respect your choice of not sending your user count.

By default, the extension sends a small message once every day you've used it to [Simple Analytics](https://www.simpleanalytics.com/#why).
Simple Analytics respects your `DO NOT TRACK` browser setting so by having this enabled in your browser, this setting is implicitly enabled.

Please read about it in our [Privacy Policy](../blob/main/docs/PRIVACY_POLICY.md) file.

On Firefox, this setting also follows Firefox's built-in `technicalAndInteraction` data collection consent.

The Analytics Data is always available [at this link](https://dashboard.simpleanalytics.com/extension.again.whysalesforce).

<!--
## GIF
-->

# Technicalities

## Location

The function which sends the ping message is in `src/salesforce/analytics.js` and is called `checkInsertAnalytics`.

## Implementation

The function checks the setting and the last time a ping was sent. If the setting is enabled or the ping was already sent for the current day, it halts; otherwise, it adds both `https://queue.simpleanalyticscdn.com` and `https://simpleanalyticscdn.com` to the current page "Content-Security-Policy" (if present; or it creates a new one) then sends the ping by retrieving a GIF.

The path is `/` for daily usage pings and `/new-user` for new users. 
The extension version is sent as `utm_source`.

On uninstall, if pings are enabled, a ping is sent to `/uninstall` with the extension version as `utm_source`.

> Last Updated at: v2.2.6
