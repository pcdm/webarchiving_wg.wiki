## Time/Place

February 20, 2018 - 9am Pacific / noon Eastern

Join from PC, Mac, Linux, iOS or Android: https://zoom.us/j/166994585

Or Telephone:
    Dial(for higher quality, dial a number based on your current location)：
        US: +1 646 876 9923  or +1 669 900 6833  or +1 408 638 0968 
    Meeting ID: 166 994 585
    International numbers available: https://zoom.us/zoomconference?m=WaxeNCpdrNkSl-AK3hx5npyEWuwQ7QHT

## Facilitator/Notetaker

* Facilitator: Anna Perricci
* Notetaker: Dragan Espenschied


## Agenda

* Data model drafts with visualizations: [1](https://docs.google.com/drawings/d/1YiY-tQ4HnNVf-fU-cX50OdWX1xwdImji4Cl63LBS9gM/edit?usp=sharing) and [2](https://docs.google.com/drawings/d/1qQRTelC4XOL-rrzvz3iNZ81y3DBDvYnm5e5xOE9QEsU/edit?usp=sharing) (Martin & Ilya)
* Information sharing about the data model being developed by the [Cobweb project](https://www.cdlib.org/services/cobweb/) (Kathryn)


## Notes

Participants:
* Dragan Espenschied (Rhizome/Webrecorder)
* Martin Klein (Los Alamos National Labratory)
* Ilya Kreymer (Rhizome/Webrecorder)
* Charlotte Nunes (Lafayette College)
* Anna Perricci (Rhizome/Webrecorder)
* Kathryn Stine (CDL/Cobweb)
* Joshua Westgard (U Maryland)

Martin converted Ilya's description into a diagram—see google drawing:
https://docs.google.com/drawings/d/1YiY-tQ4HnNVf-fU-cX50OdWX1xwdImji4Cl63LBS9gM/edit
Martin's suggestions are highlighted in red.

Discussion around what would be a good, more abstract way to model a collection.

Should a merged cdx file (from all WARCs contained in a collections) be present at the collection level, or should there be various cdx files for each contained WARC file?

Ilya: A top-level cdx file makes the collection immediately replayable. The draft currently suggests a top-level CDX file encompassing all of the collections, and possibly more CDX files should the collection be composed of several WARC files. Usually collections are made up from different "sessions" (Webrecorder-speak) or "crawls".

Kathryn: What should be the metadata for the whole collection?
Dragan: Discovery within repositories should be a goal: Full collections mostly make sense for data analysis, but different "entry points" could be described on a document-access level, bringing web resources to the same level of discoverability as, for instance, PDFs.

Kathryn asks for clarification about "entry point".
Ilya: An entry point is a URL + Timestamp (so, not a "seed URL"), that can serve as a starting point for exploration; "entry point" is an attempt at a rather neutral term that can work not matter how the web archive was created or accessed.
Martin: It would be useful to describe use-cases for entry points. Next time, call participants should present use-cases.
Anna: A call for entry point use cases should be put on the mailing list.
The group agrees.

The group agrees on cloning the diagrams and working on suggestions for next session.

Agreements on what should be expressed in the draft:
•	Access copy = preservation copy — a web archive system should be able to replay the web collection right from the repository.
•	Discovery — web archive should expose entry points and possibly full text indexes so a repository system can direct users to meaningful resources within a web collection.
•	More points to be derived from use-cases.
Anna, Ilya & Dragan will put together a draft submission for IIPC that will discuss use-cases.

Kathryn presents Cobweb (https://www.cdlib.org/services/cobweb/) concepts and work to date.

Overview of data model and anticipated next steps. Goal: prevent duplication of effort and unify collecting efforts.

Currently at Version 7 but further refinement in progress

Abstracts up from seed as basic unit. Resources – ‘holdings’

Annotation options very important especially with institutions ‘claiming’ responsibility for collecting within collaborative projects (i.e. IIPC collecting around Olympics). Notes can be added at any time including to indicate depth of capture/crawling, dates of collecting, scoping information

Martin: overlap with PCDM might be possible in the metadata space.

Group decides on next call to happen in early April (note this scheduling will be deferred until after LDCX in late March)


### Next Steps

Review, comment on current working draft: https://docs.google.com/drawings/d/1DG1CkydS8LvRFLnAULYK0BCNh1J4ZBothqUD2WBKd20/edit
