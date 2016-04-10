## Documentation Structure

### Problem:

The K-9 wiki is hard to navigate. It doesn't provide a useful run-down of information. While it's easy to modify, the majority of the information doesn't change that often anyway.

Meanwhile the website says 'see the Wiki'.

### Proposal:

Separate out the development material (GSoc Projects, design thoughts, etc) from the user documentation. Move all the user documentation (directly at first, then tidying up) to the website. Re-title GSoC and other remaining pages so they are easy to find.

Write up a new page for each non-release milestone in the current project.

## Design Overhaul

### Theme

There has been some controversy in the past over Material Design. 

One possibility is to design the app in such a way as people who are on a certain API version ( > 20) get a Holo-style view. However I don't necessarily think that we will be able to pick such an API version.

Definitely I think we are restricting ourselves if we try and stick too closely to the Material guidelines. Given that Google has not been ultra close with them in places we should not get too concerned about them.

This shouldn't become a blocker for re-vamping the design of the app. Regardless of how some individuals feel, in order for us to present an app that is consistent with the user experience of people's devices (which is really what it boils down to in many ways, as it is about presenting an intuitive UI) we need to adopt some changes.

For example, our use of Fragments or lack of same. We should work towards removing the use of ListActivity and replacing them with ListFragments.

### Navigation Drawer

We could also look at introducing a Navigation Drawer (see http://mikepenz.github.io/MaterialDrawer/ ) to go between accounts rather than the panel. Ultimately information about disk usage (while useful for debugging where space is being used) is not really information that needs to be shown all the time.

![Mikepenz - Materialdrawer](https://raw.githubusercontent.com/mikepenz/MaterialDrawer/develop/DEV/github/screenshots1.jpg)

We could have a list like the following

* Unified Inbox
* All Unread
* Account 1
* * FavouriteFolder1 (e.g. Inbox)
* * FavouriteFolder2 (e.g. Trash)
* Account 2
* * FavouriteFolder1 (e.g. Inbox)
* * FavouriteFolder2 (e.g. Trash)

Tapping an individual account would go to the folder list.

### Folder List

The folder list itself needs re-working to support sub-folders. Using the navigation drawer we could provide quick-links back up so not have to worry too much about depth. We can limit to displaying the parent folder, folders at this level and the one below.

e.g. for MyFolder/SubFolder

Folders

* MyFolder (12 unread) (Star) (Subfolder Icon goes to 'MyFolder')
* MyFolder2 (12 unread) (Star)

MyFolder

* SubFolder (12 unread) (Star) (Subfolder Icon goes to 'Subfolder')

Or we could make all folders with subfolders show their sub folders at the top of the list fragment:

e.g.

MyFolder:
* SubFolder (6 unread) (Star) (Tapping it goes to SubFolder)
* Email in MyFolder
* Email2 in MyFolder

### Actions

We should not show (by default) actions like 'refresh' which can be done by pulling down the list - a concept users are familiar with. 

We should move actions like 'Add account' to the settings / preferences interface, as it is not a frequent action post-setup. Similarly 'Settings Import/Export' doesn't deserve a place.

Actions like 'Expunge' are not very useful for most people and so should be hidden by default. A link to 'Folders' is not useful if we design the navigation better.

'Check mail' again can be removed due to pull-refresh.

Compose could optionally be moved to a Floating Action Button

### Notifications

We've talked in various comment sections about improving error handling and showing unreads.

We should introduce a sort of 'social media-style' notifications screen (with less prominence than they usually get). This would show new emails and errors (in as a friendly fashion as possible). Default actions for incoming email would be similar to the notification pop-up. 

For errors it would be possible to re-try it. Actions where will failed to provide a friendly error and which were 'interesting' would provide a 'Report error' option to download a debug log.

For synchronization errors it would be possible to see which synchronization action was failing and why, allowing users to cancel individual synchronization failures.

It would be linked from the current notifications entry.

This would replace all K9mail-errors. It would also replace all status lines reading stuff like 'IOException: Remote socket closed'

### Message Composition

I don't think we need to make more changes here, except for supporting rich text editing at some point. For now, with the Beta changes it's a lot more useable.
