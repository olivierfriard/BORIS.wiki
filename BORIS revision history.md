BORIS revision history
======================

2014-09-12:
v. 1.62
* fixed a bug after edit event trigger (events are no more editable in events table)

2014-09-12:
v. 1.7 RC2
* fixed a bug after edit event trigger (events are no more editable in events table)

2014-09-04:
v. 1.7 RC1
* added "Normal speed" button to toolbar (set play rate to 1)
* added a playback speed step value option to allow user to custom the play rate changing
* added "Snapshot" button to toolbar. The snapshot is saved on the media file path in PNG format.

2014-09-03:
v. 1.7 RC1
* revert migration to python 2.7 due to PyInstaller incompatibility

2014-07-24:
v. 1.7 RC1
* migration to python3
* modified subtitles function for creating subtitles for selected observations

2014-07-18:
v. 1.7 RC1
* add function for creating subtitles for the current observation


2014-07-17:
v. 1.61
* map creator: .boris_map extension is added to coding map file (if not present)
* map creator: added function to edit map name
* added alert when no focal subject is defined ( if option checked in Preferences window )

2014-07-11:
v. 1.6


2014-06-28:
v 1.6 RC7
* fixed bug in state event with coding map
* added possibility to remove modifier from coding map
* added function for checking update for Release Candidate
* added custom color and opacity for coding map region
* changed project format version (now 1.6)
* modified license GPL2->GPL3

2014-06-26:
v 1.6 RC6
* fixed bug in setting modifier function
* fixed bug in Subject description (Empty description avoid closing project window)

2014-06-20:
v 1.6 RC5
* fixed bug in Map creator close function (BORIS was closed)
* fixed bug in save map function in Map creator tool

v. 2014-06-19:
v 1.6 RC4
* added dialog box when observation double clicked in observations list (Open or Edit)
* added function for importing behaviors configuration from JWatcher (Global Definition File)
* fixed old bug in media_file_information function
* fixed event interval selection (various time formats allowed)

2014-06-09:
v. 1.6 RC3
* added modifiers editing window: modifiers are not more manually modifiable and can contain a quick key access
* fixed bug when key code various event and event with coding map is selected


2014-05-30:
v 1.521
* fixed bug in exclusion matrix window: the excluded behaviours were manually editable.

2014-05-27:
v 1.6 RC2
* added coding map feature
* added possibility to have more sets of modifiers for an event

2014-05-21:
v 1.52
* Bug fixed in time budget function (saving results)

2014-05-16:
v 1.6 RC1
* replaced modifier selection window with dropdown box with a window with radiobuttons
* added current modifier visualization in the panel above the media player
* added feature: a current event with modifier is now closed when the same event with different modifier is triggered
* added feature: more sets of modifiers can be defined ( alone,collaborating|  )

2014-05-16:
v 1.51
* fixed bug when automatically closing an event (wrong time format type)

2014-05-15:
v 1.5

2014-05-08:
v 1.5 RC2
* fixed bug in function that determine start and stop event (float -> decimal)
* fixed bug in double-click subjects list function
* fixed bug with time offset when observation was reopened

2014-05-05:
v 1.5 RC1

* added independent variables to project
* added the possibility to filter in the observations list window
* added statistics for each modifier to time budget 
* added track for each modifier to diagram
* added message when events are not paired during analysis
* added project file path to project window
* added list of media in "export events" function

* fixed bug on unicode key that code more events
* fixed bug on play/pause before and after code selection for multi code keys
* fixed bug on import behaviors/subjects configuration from project function
* fixed bug on observations list in the project window (media were not displayed)
* fixed bug in saving project function when project opened from command-line
* fixed bug in "jump to" function when more media enqueued
* fixed bug in "jump forward" and "jump backward" functions when more media enqueued
* fixed bug when time offset was negative

2014-01-15:
v. 1.23
* VLC embedding Mac OS X problem: replaced set_agl by set_nsobject function
* fixed buttons position in "exclusion matrix" window
* added function to embed/detach the media player from main window (see preferences) for media player #1 and #2
* added editing of observation when media is not found

2013-12-17:
v. 1.23
* added "Close project" function
* added a label over the media player to show focal subject, current media time etc...

2013-12-16:
v. 1.23
* added sorting function for subjects and behaviors: sorting order can be arbitrary or alphabetical


2013-11-22:
v. 1.22
* modified the "Export events" function: 2 formats are now available:
  * Tabular format (events from current observation)
  * Behavioral strings format for use (compatible with BSA)
* fixed bug in Mac OS X version


2013-10-15:
v. 1.21
* added control of subject and code in event editing function:
do not more return error if the code or subject in the edited event do not more exist in the list.
* added confirmation dialog box for behavior deleting in the project editing window
* added confirmation when behaviors or subjects that are used in observation are deleted
* added a function to import behaviors and/or subjects from an other project
* added sound confirmation if key pressed (optional see Preferences to activate)
* added string format to the "export events" function


2013-10-03:
v. 1.2
* migrated media player from Qt Phonon to VLC Media Player
* added serial playing of media with cumulative time for events
* project file format changed 0 -> 1 (file extension is now .boris)
* added conversion for project file format (from .obs to .boris)
* added "check for updates" function
* live observation has now a decimal precision
* check observation id before "new observation" window closure
* removed "add second video" check box



2013-09-30:
v. 0.58
* fixed bug when creating new project


2013-07-23:
v. 0.57:
* fixed bug on project initialization (behaviors already present were not deleted)
* add control of running observation before opening a project (ask user for closing observation or continuing)
* add control of unsaved project before opening a project


2013-05-14:
v. 0.57:
* added automatic backup function. Interval value can be modified from the preferences window. (0 -> no backup)
* fixed bug when user Create a new project and then push Cancel button.


2013-05-14:
v 0.56:
* fixed minor bug introduced in previous version


2013-05-13:
v. 0.56:
* fixed serious bug with exclusive states on multiple subjects observations (reported by Laura Ozella).

2013-04-19:
v. 0.55:
* fixed bug on live observation setup

2013-04-16:
v. 0.54:
* new version 0.54
* merged video and audio toolbox tabs in audio/video tab
* fixed bug during savind filename for audio observations

2013-04-09:
v. 0.53:
* add "add event" function
* add "media info" with "file" utility

2013-04-08:
v. 0.521
* removed mandatory key from subjects configuration (sent to Valentina Matteucci)

v. 0.53:
* time budget with many observations and subjects
* diagram with many subjects


2013-04-04:
v. 0.53:
* fixed bug on function key


2013-04-03:

v. 0.53:
* modified project file format (from XML to JSON)
* add capacity to do many observations in project
* add time laps to preferences window

2013-04-02:
v. 0.53:
* add preferences window

2013-03-15:
v. 0.52
* fixed error in time budget and visualization
* added table view with subjects

2013-03-14:
* fixed bug in pausing (replaced audio pauses correctly now)
* add table widget for subject
* add save/load subjects function in project

2013-03-11:
v 0.51:
* fixed bug in leAudioFileName component name
* fixed bug in video file memorizing

2013-03-06:
v. 0.5:
* fixed bug in time budget results export function
* fixed SVG diagram export

2013-03-04:
v. 0.5:
* add "stop" if key pressed during current behaviour
* round time to first decimal
* add choice of subject to analyze in time budget
* replace behavior description by behavior code in diagram


2013-02-24:
v. 0.5:
* export/import observations with subjects
* subject in 2nd column of observations table
* modified hh:mm:ss format in hh:mm:ss.s


2013-02-18:
* started version 0.5 with subject


2013-02-12:
v. 0.11
* add "Data visualization" menu option: observations can be plotted in SVG format
* add more functions to time budget: behaviours are now excluded when calculating the time budget 

2013-02-11:
v. 0.10
* time offset can now be negative
* time offset is saved in project file


2013-01-26:
v. 0.10
* modified video syncro by clicking on observations:
  * Now the time offset is sustracted.
  * The second video/audio is also synchronized

2013-01-25:
v. 0.09
* tested observation project made with v7 -> OK
* tested import of etogram exported with v7 -> OK
* changed program name to BORIS
* fixed export/import configuration of observations
* fixed the playing with modified speed at end of video (now the video stops playing)
* changed the default time format to hh:mm:ss


2013-01-24:
v. 0.08 (BORIS))
* add control of options "replace audio" and "second video". Now they are exclusive.
* time offset can be set in hh:mm:ss format
* added a label in status bar for displaying the time offset


2013-01-23:

* reorganized the whole directory
* add obs extension when project saved without extention when *.obs filter is active
* edit project: check replace audio check box if necessary
* edit project: check second video check box if necessary