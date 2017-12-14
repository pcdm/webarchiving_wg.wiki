## Time/Place

This meeting is a hybrid teleconference and IRC chat. Anyone is welcome to join. Here is the info:
* Time: 11:00am Eastern Daylight Time US (UTC-4)
* Call-in info: https://zoom.us/j/297255932

## Facilitator/Notetaker

* Facilitator: Anna
* Notetaker: Greg

## Attendees

* Anna Perricci (Rhizome/Webrecorder)
* Julienne Pascoe (Library and Archives Canada/Web Archiving Program)
* Greg Wiedeman (UAlbany)
* Ilya Kreymer (Rhizome/Webrecorder)

## Regrets


## Agenda

* Discuss very preliminary draft PCDM web archive model: https://docs.google.com/a/rhizome.org/document/d/1ueJm4fGZcHAYLs8MxFC53XtikMrNGpUO3kov5nXDZwA/edit?usp=sharing
* Discuss UAlbany use cases (https://github.com/pcdm/webarchiving_wg/blob/master/ualbanyUseCase.md)
* Discuss other use cases?

## Meeting Notes

### Introductions
* Ilya Kreymer (Rhizome/Webrecorder)
* Anna Perricci (Rhizome/Webrecorder)
* Julienne Pascoe (Library and Archives Canada/Web Archiving Program)
* Charlotte Nunes (Lafayette College)
* Martin Klein (Los Alamos National Labratory)
* Greg Wiedeman (UAlbany)

### Discussion

* Charlotte talked about their work with Samvera and how their long term plan includes Web Archives
* Greg talked about UAlbany's example of linking web archives with archival description
* Ilya spoke about the Webrecorder use case
	* Webrecorder wants to store data using PCDM and replay from that with Wayback
	* Wrote draft data model in Google Doc and asked for feedback
		* ([https://docs.google.com/document/d/1ueJm4fGZcHAYLs8MxFC53XtikMrNGpUO3kov5nXDZwA/edit](https://docs.google.com/document/d/1ueJm4fGZcHAYLs8MxFC53XtikMrNGpUO3kov5nXDZwA/edit))
	* What use cases this meets and which it doesn't

* Martin recalled his experience modeling tweets
	* Suggests keeping it simple and thinks this model is on the right track

* Ilya went over the draft model in more detail
	* Should cover both Crawl Definitions and Recordings from Webrecorder
	* Top level is CDX index
	* Can add some EntryPoints for Seeds or Mementos
		* Smaller number of EntryPoints when crawl/recording can have 1,000s of URLs
	* Later will define metadata for seeds and crawls, may be out of scope at least for now

* Julienne spoke about their use case
	* Have web archives created both by Heritrix and Archive-It

* Martin suggested that the diagramming is the next step
	* Provides a more structured overview, easier to digest
	* Ilya agrees, willing to work on it with Martin
	* Julienne suggested that might be a good point for collaboration
	* Martin also said that diagrams are easier to share and ask for feedback on

* Greg spoke about the UAlbany use case
	* Real need is to connect archival description to Web Collection/WARC records
	* A bit complex since it includes out of scope things
	* Thinks Ilya's example actually may would with EntryPoint objects
		* really only needs space for IDs or URIs connected to the WebArchiveCollection
	* Ilya asked about Partner Data API, Greg said he would add link to some documentation
	* [Some basic Archive-It Partner Data API examples](https://github.com/UAlbanyArchives/describingWebArchives#examples-1)
	* Greg will try and pull some JSON examples for the data that requires a login and make them available
	* [Partner Data API Sample here](https://github.com/pcdm/webarchiving_wg/tree/master/partnerDataAPI)

### Next Steps

* Ilya and Martin will work on diagramming the draft data model
* Schedule next meeting, probably early February with holidays
