# Introduction

To "Sort your Tabs" means to order your favourite Tabs.

To read about what constitutes a Tab, please [read this article](What-is-a-Tab).

To read about how to sort your Tabs manually, please [read this article](Manual-Sort).

#### Tip
Your pinned Tabs will be excluded from the Sort action. You have to manually reorder them.

To read about what is a pinned Tab, please [read this article](Pinned-Tabs).

# Actions
There are 2 ways to automatically Sort your Tabs.

## Settings page
In the Settings page, you'll find one which enables you to choose how you'd like the Tabs to be sorted.

Please refer to [the wiki page](Keep-Tabs-Sorted) for this setting for further info.

## Salesforce

### Context Menu
When you're on a Salesforce Setup page, right-click on any of your Tabs then move your mouse to `Again, Why Salesforce` and click `Sort Tabs` in the sub-menu; move again your mouse to the option you'd like your Tabs to be sorted by.

> ![Warning](https://img.shields.io/badge/Warning-orange)
> 
> The Context Menu sorting was created to be a one-off sort.
> This means that the Tabs won't stay sorted if you add a new Tab into the mix.

You may use both the persistent sorting from the Settings and sort your Tabs with the Context Menu to temporarily sort them by another field and then restore the original sorting option when you navigate to another page.

> ![Tip](https://img.shields.io/badge/Tip-gray)
> 
> If your Tabs are not sorted or if they're sorted by another field (i.e., they're sorted by Label and now you want to sort them by URL), they'll be sorted ascending by default.
> 
> If you'd rather have them sorted descending, simply follow the same steps as above and click on the same sorting field.

> ![Warning](https://img.shields.io/badge/Warning-orange)
> 
> The opposite applies for "Click Count" and "Click Date" which sort descending by default; then ascending.
> This is due to the fact that if you sort by these fields it's probably due to the fact that you want to find one of your most used or most recently used Tabs.

## Example

We have five items.
Each item has 5 possible pieces of information: **Label**, **URL**, **Organization** (Org), **Click Count**, and **Click Date**.

- The Org value may be missing.
- The Click Count value may be missing.
- The Click Date value may be missing.

### The Items

_Click Date here is shown as an actual date in format YYYY/MM/DD but is actually stored as the result of `Date.now()`; the example still stands._

| Name | Label | URL | Org | Click Count | Click Date |
|-|-|-|-|-|-|
|**A**|Gamma|d.com|mycustomorg3|3|2026/04/05|
|**B**|Alpha|b.com|mycustomorg5|7|2026/01/06|
|**C**|Epsilon|e.com|_(none)_|4|2025/12/25|
|**D**|Beta|a.com|mycustomorg2|10|2026/01/01|
|**E**|Delta|c.com|mycustomorg4|_(none)_|_(none)_|

### Sorting Results

| Sort By | Ascending Order | Descending Order |
|---------|-----------------|------------------|
| **Label** | B (Alpha) → D (Beta) → E (Delta) → C (Epsilon) → A (Gamma) | A (Gamma) → C (Epsilon) → E (Delta) → D (Beta) → B (Alpha) |
| **URL** | D (a.com) → B (b.com) → E (c.com) → A (d.com) → C (e.com) | C (e.com) → A (d.com) → E (c.com) → B (b.com) → D (a.com) |
| **Org** | C (none) → D (mycustomorg2) → A (mycustomorg3) → E (mycustomorg4) → B (mycustomorg5) | B (mycustomorg5) → E (mycustomorg4) → A (mycustomorg3) → D (mycustomorg2) → C (none) |
| **Click Count** | E (none) → A (3) → C (4) → B (7) → D (10) | D (10) → B (7) → C (4) → A (3) → E (none) |
| **Click Date** | E (none) → C (2025/12/25) → D (2026/01/01) → B (2026/01/06) → A (2026/04/05) | A (2026/04/05) → B (2026/01/06) → D (2026/01/01) → C (2025/12/25) → E (none) |

> Last Updated at: v2.2.0