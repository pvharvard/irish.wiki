Welcome to the irish wiki!

This system is designed to track and analyze Irish music.  This genre of music is typically short tunes that are invariably dances such as reels, jigs, and hornpipes.  The standard notation for Irish music is known as "abc" format which is an ASCII text representation of a single-line tune.  

The data has been scraped from the web site:  thesession.org using a python scraping and Beautiful Soup.

The classes are:

* **Tune**: contains information about the tune.
* **Measure**: is a short unit of music consisting of several notes.  To make the system searchable on any measure (assuming we get there), we are extracting the measures as a sequence of intervals between successive notes. 
* **Name**: since the Irish tunes tend to have multiple names that are often unrelated.
* **Version**:  contains the key, rhythm, and the abc notation for different versions of the same tune.  
* **SetMate**:  has very little around it yet, but tunes are often recorded in groups as sets of 2-3 tunes.  We don't have full information on these, but are recording the co-occurrence of tunes.  This should probably change to tune id's instead of names, but we'll likely refactor it later given time.
* **TuneMeasureLoc** is a join table that enables measures to be transposed and ordered within a tune to reconstruct the original tune.

The data folder contains the tuneData.txt with most of the information on the titles, recordings, ids, also-known-as names, co-recordings (set).  The directory below that contains the abc for the different versions of each tune listed by TuneId.  These were extracted from theSession.org using the python scripts included.


