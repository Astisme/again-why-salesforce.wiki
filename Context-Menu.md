# Introduction
`Again, Why Salesforce` uses the `Context Menu` to let you run very different actions in an instant.
The `Context Menu` is the menu you see when you right-click on the page or on your Tabs.
All the actions created by this extension are found performing a right-click, then moving your cursor to the `Again, Why Salesforce` entry towards the bottom and then moving it again to a sub-menu item (and eventually another sub-menu item within that sub-menu).

# Example Page Action
Let's say you want to "Open in another Org". This is the schema you should follow:

&#45; Right-click on the page (not on a link)

|- Move your cursor to `Again, Why Salesforce`

&nbsp;|- Move your cursor to "Open in another Org" + Left-click on it

# Example Tab Action
Let's say you want to "Remove this Tab". This is the schema you should follow:

&#45; Right-click on the Tab you which to remove

|- Move your cursor to `Again, Why Salesforce`

&nbsp;|- Move your cursor to "Remove Tab(s)" (this is known as the Group)

&nbsp;&nbsp;| - Move your cursor to "This Tab" + Left-click on it

As you can clearly see, this action requires you to navigate 2 sub-menus


Here you'll find which actions are available and what will happen when you use them.

# Page Actions
To get to these actions, make sure to click on the page and NOT on your Tabs.
|Name|Effect|
|-|-|
|[Open in another Org](Open-Other-Org)|Launch the related modal directed to the current page (but another Org)|
|[Settings](Settings)|Open the Settings page|
|[Import Tabs](Import-Tabs)|Show the related modal to start the Import process|
|[Export Tabs](Export-Tabs)|Show the related modal to start the Export process|
|[Save as Tab](Save-a-Tab)|Save the current page as a Tab|
|[Remove Tab](Remove-a-Tab)|Remove the current page from your Tabs|
|[Manage Tabs](Manage-Tabs)|Show the related modal to start managing your Tabs|

# Tab Actions
To get to these actions, make sure to click on one of your Tabs.
|Name|Group|Effect|
|-|-|-|
|[Open in another Org](Open-Other-Org)|-|Launch the related modal directed to the Tab page (but another Org)|
|[Settings](Settings)|-|Open the Settings page|
|Toggle Org|Update Tab|Toggles the Org related to the selected Tab: if the Tab has no Org set, it will have the current link Org; if it does have one, it will become a generic Tab|
|Other Updates|Update Tab|Creates a modal with only the selected Tab where you'll be able to update anything about it|
|Make first|Move Tab|Moves the Tab to the beginning of the list (but does not pin the Tab)|
|Move left|Move Tab|Moves the Tab one spot towards the beginning of the list (but does not pin the Tab)|
|Move right|Move Tab|Moves the Tab one spot towards the end of the list (but does not unpin the Tab)|
|Make last|Move Tab|Moves the Tab to the end of the list (but does not unpin the Tab)|
|Pin|Move Tab|Adds a Tab to the end of the Pinned list and pins it|
|Unpin|Move Tab|-|
|-|-|-|
|-|-|-|
|-|-|-|
|-|-|-|
|-|-|-|
|-|-|-|
|-|-|-|
|-|-|-|
|-|-|-|
|-|-|-|
|-|-|-|
|-|-|-|
|-|-|-|
|-|-|-|