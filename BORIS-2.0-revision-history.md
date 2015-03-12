2015-03-12:
v. 2.0 RC6

* fixed bug in frame-by-frame mode when media path contains space(s)
* fixed bug in frame-by-frame mode when media frame-by-second value is not integer


2015-02-09:
v. 2.0 RC5

* added time offset for second player
* time budget: added inter-events intervals mean
* added ODS format to "export events" function
* fixed bug in plot events function for live observation


2015-01-13:
v. 2.0 RC4

* removed time offset from media time visualization
* added qdoublespinbox to "jump to specific time" window when time format is "seconds"
* removed subtitles visualization after selecting "next" or "previous" media


2015-01-09:
v. 2.0 RC3

* fixed problem on visualization (diagram) when STATE events were not paired. 
* fixed problem when comments in event contain special characters (was not possible to reopen observation)
* improved the observations counter in Observations list window (now the counter indicate the number of filtered observations)

2014-12-05:
v. 2.0 RC3

* added "export aggregated events" function (tab and SQL format)
* removed automatic subtitles visualization from BORIS

2014-11-26:
v. 2.0 RC3

* added subjects to observations filter
* added event status (START/STOP/POINT) to "export events/tabular format" function
* added possibility to export events (tabular and strings) from selected observations 
* modifiers are now in separated fields in exported events
* added options to include/exclude modifiers from subtitles


2014-11-21:
v. 2.0 RC2

* fixed bug in deleting subject function when subject empty

2014-11-18:
v. 2.0 RC1 (replace v. 1.7)

* added frame-by-frame mode (require the ffmpeg multimedia framework https://www.ffmpeg.org )

