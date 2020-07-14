# Overview

There are many types of elections. We need a base set of data that shows how these different types of elections are handled in an ElectionGuard end-to-end verifiable election (or ballot comparison audits).

We worked with InfernoRed, VotingWorks, and Dan Wallach of Rice University (thanks folks!) to develop a set of conventions, tests, and sample data (based on a starting dataset sample from the Center for Civic Design) that demonstrate how to encode the information necessary to conduct an election into a format that ElectionGuard can use. The election terms and structure are based whenever possible on the [NIST SP-1500-101 Election Event Logging Common Data Format Specification](https://pages.nist.gov/ElectionEventLogging/index.html) (with a prettier and (mostly) more functional implementation [here](https://developers.google.com/elections-data/reference) and a [PDF for version 2](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.1500-100r2.pdf)).  The information captured by the NIST standard is codified into an `election manifest` that defines common elements when conducting an election, such as locations, candidates, parties, contests, and ballot styles.

ElectionGuard uses the data contained in the Election Manifest to associate ballots with specific ballot styles and to verify the accuracy of data at different stages of the election process.  Note that not all of the data contained in the Election Manifest impacts the computations of tallies and zero-knowledge proofs used in the published election data that demonstrates end-to-end verifiability; however it is important to include as much data as possible in order to distinguish one election from another. With a well-defined Election Manifest, improperly formatted ballot encryption requests will fail with error messages at the moment of initial encryption; the enforcement of any logic or behavior to prevent overvoting or other malformed ballot submissions are handled by the encrypting device, not ElectionGuard.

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

At least in the United States, many complications are introduced by voting simultaneously on election contests that apply in specific geographies and  jurisdictions. For example, a single election could include contests for congress, state assembly, school, and utility districts, each with their own geographic boundaries, many that do not respect town or county lines.  The ElectionGuard Election Manifest data format is flexible to accommodate most situations, but it is usually up to the election commission and the external system to determine what each component of the manifest actually means.

In the following examples, we will work through the process of defining different election types at a high level and describe the process of building the election manifest.

### Geographic and Ballot Style Breakdown

Each election can be thought of as a list of contests that are relevant to a certain group of people in a specific place. 
 In order to determine who is supposed to vote on which contests, we first need to define the geographic jurisdictions where the election is taking place.  [The NIST Guidelines](<https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.1500-100r2.pdf>) present an excellent discussion of the geographic interplay of different contests. The diagram from page 12 is presented below.

![](https://res.cloudinary.com/electionguard/image/upload/v1586960923/nist-election-model-uml.png)

As the diagram shows, congressional,  state assembly, school district and other geographic boundaries project onto towns and municipalities in different ways. Elections manage this complexity by creating unique ballot _styles_ that present to voters only the contests that pertain to them. Different jurisdictions use terms such as wards, precincts, and districts to describe the areas of overlap that guide ballot style creation. We will use `precinct` but `ward` and `district` could be used instead.

### Contests, Candidates and Parties

In most cases, a resident of a specific _precinct_ or location will expect to see a certain list of contests that are relevant to them.  A contest is a specific collection of available choices (_selections_) from which the voter may choose some subset.  For the ElectionGuard Election Manifest, each possible selection in a contest must be associated with a candidate, even for Referendum-style contests.  If a contest also supports write-in values, then a write-in candidate is also defined.  Candidates may also be associated with specific parties, but this is not required for all election types.

## Introducing Hamilton County, OZ

To help disambiguate, let's look at an example.

### Geographic Jurisdictions

Hamilton County includes 3 townships: LaCroix, Arlington, Harris.  The town of LaCroix also has a utility district that comprises its own precinct for special referendums. Arlington has two distinct school districts.  The county is also split into two congressional districts, district 5 and district 7.

![Hamilton County Electoral Map](https://res.cloudinary.com/electionguard/image/upload/v1593617785/hamilton-county-district-map_xxki0z.png)

The congressional boundary between districts 5 and 7 splits the LaCroix and Arlington townships. As a result, LaCroix consists of 1, 2, or 3 distinct precincts depending on which contests are in effect.

### The General Election Contests

A **general election** will occur in Hamilton County.  The county is voting along with the rest of the province, and the county is responsible for tabulating its own election results.

For the `general` election, the following sets of contests (and associated geographic boundaries) obtain:

1. **The National Contests** - President and Vice President.  This contest demonstrates a "vote for the ticket" and allows write-ins
2. **Province Contests** - Governor - this contest demonstrates a long list of candidate names
3. **Congressional Contests** - Congress Districts 5 and 7 - these contests demonstrate how to split a district using multiple ballot styles
4. **School District Contests** - School Board - these contests demonstrate contests with multiple selections (_n-of-m_) and allow write-ins
School Board, and Utility district referendum to show ballot style splits
5. **Utility District Contest** - Utility District - This contest demonstrates a referendum-style contest with long descriptions and display language

For the `party-primary-closed` sample, a single US Senator (statewide) race is shown.
