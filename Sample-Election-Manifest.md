# Overview

There are many types of elections. We need a base set of data that shows how these different types of elections are handled in an ElectionGuard end-to-end verifiable election (or ballot comparison audits).

We worked with InfernoRed, VotingWorks, and Dan Wallach of Rice University (thanks folks!) to develop a set of conventions, tests, and sample data (based on a starting dataset sample from the Center for Civic Design). The election terms and structure are based whenever possible on the [NIST SP-1500-101 Election Event Logging Common Data Format Specification](https://pages.nist.gov/ElectionEventLogging/index.html) (with a prettier and (mostly) more functional implementation [here](https://developers.google.com/elections-data/reference) and a [PDF for version 2](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.1500-100r2.pdf)).

Note that many of these data samples _do not_ affect the computations of tallies and zero knowledge proofs used in the published election data for end-to-end verifiability; if they do they will be noted specifically. They are provided for convenience but also for testing purposes and potentially as part of certification exercises. Improperly formatted ballot encryption requests will fail with error messages at the moment of initial encryption; the enforcement of any logic or behavior to prevent overvoting or other malformed ballot submissions are handled by the encrypting device, not ElectionGuard.

In addition, since json files do not accommodate comments, all notations and exceptions are documented in this readme.

## Election Data Structure

[Elections are characterized into types by NIST](https://developers.google.com/elections-data/reference/election-type) as shown in the table below

election type | description
------------- | ----------------
general  | For an election held typically on the national day for elections.
partisan-primary-closed | For a primary election that is for a specific party where voter eligibility is based on registration.
partisan-primary-open | For a primary election that is for a specific party where voter declares desired party or chooses in private.
primary | For a primary election without a specified type, such as a nonpartisan primary.
runoff | For an election to decide a prior contest that ended with no candidate receiving a majority of the votes.
special | For an election held out of sequence for special circumstances, for example, to fill a vacated office.
other | Used when the election type is not listed in this enumeration. If used, include a specific value of the OtherType element.

We present two sample manifests: `general` and `partisan-primary-closed`. The core distinction between the two samples is the role of party: in general elections voters can choose to vote for candidates from any party in a contest, regardless of party affiliation. In partisan primaries voters can only vote in contests germane to their party declaration or affiliation. As such, `special`, `runoff`, and `primary` election types will follow the `general` pattern, and `partisan-primary-open` will follow the `partisan-primary-closed` pattern. Open `primary` elections can follow either pattern as determined by their governing rules and regulations. (As noted above, ElectionGuard expects properly-formed ballots; e.g., it would error and fail to encrypt a ballot in an `open-primary-closed` election if a contest with an incorrect party affiliation were submitted (as indicated by the ).)

## Ballot Styles and Geography

At least in the United States, many complications are introduced by voting simultaneously on election contests that apply in specific geographies and  jurisdictions. For example, a single election could include contests for congress, state assembly, school, and utility districts, each with their own geographic boundaries, many that do not respect town or county lines.

### Geographic and Ballot Style Breakdown

[The NIST Guidelines](<https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.1500-100r2.pdf>) present an excellent discussion of the geographic interplay of different contests. The diagram from page 12 is presented below.

!(<https://res.cloudinary.com/electionguard/image/upload/v1586960923/Screen_Shot_2020-04-14_at_4.39.51_PM_ycfn4s.png>)

As the diagram shows, congressional,  state assembly, school district and other geographic boundaries project onto towns and municipalities in different ways. Elections manage this complexity by creating unique ballot _styles_ that present to voters only the contests that pertain to them. Different jurisdictions use terms suchs as wards, precincts, and districts to describe the areas of overlap that guide ballot style creation. We will use `precinct` but `ward` and `district` could be used instead.

### Introducing Hamilton County, OZ

Hamilton County includes 4 townships: LaCroix, Arlington, Harris and Medford. LaCroix has a utility district that comprises its own precinct for special referendums, and Arlington faces a schoolboard election for the Pismo Beach and Somerset school districts.
!(<https://res.cloudinary.com/electionguard/image/upload/v1586974388/hamilton-county-district-map_ojswrv.png)>

In addition,the congressional boundary between districts 5 and 7 runs neatly along the Harris and Arlington township borders but splits LaCroix township in half. As a result, LaCroix consists of 1, 2, or 3 distinct precincts depending on which contests are in effect.

### Ballot style templates

For the `general` election, the following sets of contests (and associated geogpraphic boundaries) obtain:

1. US President and Vice President; Governor -- tests long candidate lists and names (the US President race is for the "ticket" of President and Vice President, and the Governor race presents a long list of candidates)
2. State Assembly and School Board with Utility district funding referendum -- demonstrates the application of contests across multiple overlapping areas
3. Mayor and Judge contests with multiple write-ins -- tests different contest configurations
4. Multiple referendums -- tests different referendum forms and types

For the `party-primary-closed` sample, the following contests obtain:

1. US Senator (statewide)
2. US House of Representatives (congressional district)

For each sample there is at least one "global" contest that appears on all ballot styles, and then breakouts and overlaps along jurisdictional lines to demonstrate different ballot style configurations.
