Welcome to the irish wiki!
Irish Music Analysis System

Proposal
The electronic world has transformed the Irish music community and provided music editors, databases, and even tune finders.   Current databases such as http://thesession.org (Links to an external site.)Links to an external site. provide 1000s of songs in ABC notation (abcnotation.com/wiki/abc:standard:v2.1) often with many variations.   Two limitations are: 

Musicians often sense that they recognize certain motifs from a song and wonder where it has been used.
Variations occur at the note or measure level, but the solution is to provide the full tune leaving the user to match up the two versions
The proposal would be to prototype a database by copying over some examples from thesession.org and tracking reels and jigs by the measure.  So each tune would be comprised of various metadata and an ordered set of measures.  One could then search (potentially independent of key) for measure-long motifs, possibly with similarity search.  In addition, the variations could be isolated on a measure-by-measure basis so trends of variations could be accessed within versions of the same tune, or perhaps between tunes.

==========================================================================================================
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


