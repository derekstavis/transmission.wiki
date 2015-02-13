# Introduction

This repository, forked from main Transmission torrent client SVN
repository was started with a series of design proposals by its owner
as a term paper theme.

The term paper is being written, it has a delimited scope and tries
to justify and explain the process behind redesigning this torrent
client. Its intention lies on fixing major flaws in Transmission 
torrent client design, trying to follow the guidelines presented 
in GTK 3.14 HIG.

Core Transmission developers are hard to reach, they stay online
at #transmission on Freenode but most of the time they are idling
or just doesn't give any feedback on interactions.

Anyway they are aware of this work, and I'm in touch with them
trying to upstream the changes as soon as they are ready to it. 
That includes how patches will be released, as there's lots of
dependencies between separate patches (deprecation of GTK_STOCK, 
migration from GtkWindow to GtkApplicationWindow, etc).

Jordan, the author of GTK client and a core developer saw the results 
of the very first changes and liked them, he was willing to help 
upstreaming.

# Milestones

## Milestone 1 - Derek's term paper

Being a theme of term paper, I hope community to understand my
needs and the actual state of development process.

Milestone 1 is for things that's covered by my term paper.
This design decisions are documented in the paper and can't be
changed without affecting its deadline, crucial for my graduation.

This will be the first patch set that will be posted to Transmission 
trac. The deadline for the patch set to be posted is April 1st.

The following items are covered in this first milestone:

* HeaderBar redesign
  * Open button
  * Create button
  * Start/Pause button
  * Title with subtitle being the current filter (Active, Paused, Seeding)
  * Filter show/hide toggle
    * Revealer
      * Torrent states (Active, Paused, Seeding)
      * Search entry

* Limits Popover
  * Checkboxes for enable/disable upload, download, ratio
  * Entries for editing limits like OS X

* Application Menu
  * Following order:
    * Open URL...
    * __Separator__
    * Start All
    * Stop All
    * __Separator__
    * Preferences
    * __Separator__
    * Message Log
    * Statistics
    * Donate
    * __Separator__
    * Help
    * About
    * Quit

## Milestone 2 - To be planed

* Refactor GtkTreeView into GtkListBox
* Get rid of status bar (maybe)
* Pull some items of sandwich menu into Headerbar icons
* Other proposals discussed and organised in milestones via GH issue tracker

