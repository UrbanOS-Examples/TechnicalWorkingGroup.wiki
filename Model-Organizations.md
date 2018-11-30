Table of contents:

* [Background](#background)
* [Model Organizations](#model-organizations)
   * [Qualifications for a "model organization"](#qualifications-for-a-model-organization)
* [Chosen model organizations / projects](#chosen-model-organizations--projects)
   * [Elastic.co](#elasticco)
      * [Pros](#pros)
      * [Cons](#cons)
      * [Misc final thoughts](#misc-final-thoughts)
   * [Apache Software Foundation](#apache-software-foundation)
      * [Pros](#pros-1)
      * [Cons](#cons-1)
      * [Misc final thoughts](#misc-final-thoughts-1)
   * [Debian Social Contract](#debian-social-contract)
      * [Pros](#pros-2)
      * [Cons](#cons-2)
      * [Misc final thoughts](#misc-final-thoughts-2)
   * [opensource.org](#opensourceorg)
      * [Pros](#pros-3)
      * [Cons](#cons-3)
      * [Misc final thoughts](#misc-final-thoughts-3)
   * [OpenStreetMap Foundation](#openstreetmap-foundation)
      * [Pros](#pros-4)
      * [Cons](#cons-4)
* [Recommendations](#recommendations)
   * [From the pptx:](#from-the-pptx)
   * [Who might we model after?](#who-might-we-model-after)
      * [Pros](#pros-5)
      * [Cons ( aka risks )](#cons--aka-risks-)
* [Preserved from original for now - this needs merged](#preserved-from-original-for-now---this-needs-merged)

---

## Background

This is currently receiving updates - we are considering this a DRAFT for now.

As part of the endeavor towards developing an open source footprint for the [SmartCity Columbus](https://www.smartcolumbusos.com/) we have asked ourselves a seemingly simple question - How do we plan to interact with the community in the context of open source. Sure we plan to use plenty of open source software components ( [open source](https://opensource.org/), [free software](https://www.fsf.org/about/what-is-free-software) - nit pick for later - reference issue [#1](https://github.com/SmartColumbusOS/TechnicalWorkingGroup/issues/1)).

The Smart Columbus Operating system itself will be built with / around a number of open source software packages. It is certainly likely there will be contributions back to these communities ( pull requests, documentation, filing issues etc ). When it comes to building a community of our own we need to think very hard about what other organizations, communities and even individuals have done. What has worked well, what has not worked.

We have taken what felt like the right approach towards this end. We have opened up a github [repo](https://github.com/SmartColumbusOS/TechnicalWorkingGroup) along with a number of [issues](https://github.com/SmartColumbusOS/TechnicalWorkingGroup/issues) to discuss the various aspects. This document is intended to combine the points as discussed in issue [#2](https://github.com/SmartColumbusOS/TechnicalWorkingGroup/issues/2) around Model Organizations - we strongly encourage you to review the comments in this issue. With this said, the wiki document is intended to be a [living document](https://en.wikipedia.org/wiki/Living_document) - just because we discussed something a particular way ( or did not mention something in the issue ) does not intend to imply we are done. This document **should** continue to be maintained as our project continues. Things change and that should be **a good thing**.

Please note this document is intended to focus on the *what* not the *how*. What *ideals* we should look look to adopt, what should we *watch out for* / look to prevent. There are other high-level issues such as license selection which will dive further into these key areas. This document is more or less a building block / foundation for future work.

## Model Organizations

### Qualifications for a "model organization"

Our goal is to build the foundation for a healthy open source community in/around Smart City Columbus. We must find out what other organizations and projects have done well and, when appropriate, look for characteristics of what not to do / avoid. We must ask ourselves a few questions about each project / community we intend to evaluate:

1. How healthy is their community?
1. Is there anything which makes this community welcoming or otherwise?
1. Have there been situations which caused fractures in the community?
1. If there were fractures, how bad - what happened and what, if any, were the warning signs

Please note, the order of these questions is not necessarily ordered or weighted - should they be?

1. How does the project / organization take feedback?
   * Issues
   * Pull Requests
   * Email / other
   * Forum / Slack?
1. Do they communicate a roadmap?
   * Are the application / project features must be publicly visible
   * Does the community have input on this roadmap?
1. How is licensing handled?
   * Existing [opensource](https://opensource.org/licenses) license?
   * Some other license?
1. Are the issues / bugs / enhancements publicly accessible?
   * May get too far into the how, what are they using for issue tracking
   * How transparent are they with bugs, exploits?
   * How do they prioritize bug fixes and security issues?
1. What kind of documentation do they provide?
   * Is the documentation stored in a revision control system?
   * What about things like api / code-level documentation?
   * implementation, administrative and operational documentation?
1. Do they publish / maintain contributors for each project
   * Contributors.md or equivalent in the code repo?
   * Release notes reference?
1. What is their process for accepting community contributions
   * Do they require a Contributor License Agreement?
   * Pull requests accepted?
   * How is the communication during the review process?
      * simple yes / no
      * some form of mentoring / code improvement?
1. Is there a code of conduct?
1. How long as the project / organization existed?
   * If this is an organization are they solely focused on open source software / products?
   * Do they follow an [open core](https://en.wikipedia.org/wiki/Open-core_model) model?

## Chosen model organizations / projects

Please take these as they are intended - an honest view without bias and with the goal of educating ourselves to be better stewards to build a great open source community. The list of organizations / projects below are for reference and to inform ourselves of what to do, what not to do and things to watch out for to keep the environment healthy and inclusive.

For now the format is not in a form / chart layout as this would likely be far too difficult to read. Not sure if it would make sense for a change in the future or not.

### Elastic.co

[Elastic.co](https://www.elastic.co/) is a software development company which started with 3 main products - each of which were being developed separately [at the time](https://www.elastic.co/about/history-of-elasticsearch). The imfamous [elk](https://www.elastic.co/elk-stack) was comprised of these three open source projects - Elasticsearch, Logstash and Kibana. The main projects eventually combined forces via the elastic.co corporation. Their products have continued to have strong adoption and continued growth in other sectors with things like beats apm and others.

The elasticsearch and other components have been open source for some time, suggest reading up on their [open source code](https://www.elastic.co/about/our-source-code) page for additional context there as well as checking out their github [org](https://github.com/elastic/)

#### Pros

1. They follow the [open core](https://en.wikipedia.org/wiki/Open-core_model)
2. They have code-generated documentation
   * [logstash-docs](https://github.com/elastic/logstash-docs)
   * [docs](https://github.com/elastic/docs)
   * [stack-docs](https://github.com/elastic/stack-docs)
1. They have clear contribution documentation
   * [elasticsearch](https://github.com/elastic/elasticsearch/blob/master/CONTRIBUTING.md)
   * [kibana](https://github.com/elastic/kibana/blob/master/CONTRIBUTING.md)
   * [beats](https://github.com/elastic/beats/blob/master/CONTRIBUTING.md)
   * [elasticsearch-ruby](https://github.com/elastic/elasticsearch-ruby/blob/master/CONTRIBUTING.md)
   * ... etc not going to enumerate all of them
1. Clearly licensed source code at the top of each project repository
   * [elasticsearch](https://github.com/elastic/elasticsearch/blob/master/LICENSE.txt)
     * including additional [licenses](https://github.com/elastic/elasticsearch/tree/master/licenses)
   * etc not going to enumerate all
1. Very active external Contributors
   * [elasticsearch](https://github.com/elastic/elasticsearch/graphs/contributors) has 1108 at this time
   * [kibana](https://github.com/elastic/kibana/graphs/contributors) has 295
   * [beats](https://github.com/elastic/beats/graphs/contributors) has 311
   * etc, not going to enumerate all
1. Clear release notes with details on changes
   * [beats](https://www.elastic.co/guide/en/beats/libbeat/6.4/release-notes.html)
   * [elasticsearch](https://www.elastic.co/guide/en/elasticsearch/reference/6.4/es-release-notes.html)
     * Nit-pick, I had to hunt around for the elasticsearch release notes vs having them linked in the release itself like beats has it
   * etc not going to enumerate all
  * Each release note found has clear references to issues resolved
1. Public Issues
   * nice use of tags / [labels](https://github.com/elastic/elasticsearch/labels)
1.  [bugs](https://github.com/elastic/elasticsearch/labels/%3Ebug) are public!
1. They have a [contributor license agreement](https://www.elastic.co/contributor-agreement)

#### Cons

1. They have a [contributor license agreement](https://www.elastic.co/contributor-agreement)
   * listed again as a con, some view this could be deter contributions
1. [x-pack](https://www.elastic.co/guide/en/x-pack/current/xpack-introduction.html) is open source [however](https://www.elastic.co/products/x-pack/open) use of certain features requires a support contract / [subscription](https://www.elastic.co/subscriptions)
   * Features like ssl and authentication/authorization require a subscription ;(

#### Misc final thoughts

Over-all I feel the elastic.co community is very healthy. There are a few aspects which could possibly be improved upon but looking at the number of contributors over time just on code is quite impressive. We could learn a lot especially when it comes to mixing open source / open core and having modules / plugins which allow for professional services and customized integrations and extensions.

### Apache Software Foundation

Rather than focus on projects which are part of the [Apache Software Foundation] we should focus specifically on how the ASF itself [works](http://apache.org/foundation/how-it-works.html).

Note this is a copy/paste from [how-it-works](http://apache.org/foundation/how-it-works.html)

```
The Apache Software Foundation (ASF) is a 501(c)3 non-profit public charity organization incorporated in the United States of America and was formed in 1999 primarily to:
   * provide a foundation for open, collaborative software development projects by supplying hardware, communication, and business infrastructure
   * create an independent legal entity to which companies and individuals can donate resources and be assured that those resources will be used for the public benefit
   * provide a means for individual volunteers to be sheltered from legal suits directed at the Foundation's projects
   * protect the 'Apache' brand, as applied to its software products, from being abused by other organizations

That's the dry fact, but how did all this come to be and what does it really mean in its details? We need to step back a little in history.
```

#### Pros

1. Functions as a meritocracy - government by merit
   * As individuals contribute code, they are eventually given access to the code repository for a given project
      * this allows each project to scale up/down independent of any other project
      * purely voluntary
1. by-product of meritocracy this prevents a top-down monoculture governing all projects
1. Very effective structure
   * ( these are copy/paste from the how-it-works page as well )
   * Board of Directors (board) governs the foundation and is composed of members.
   * Project Management Committees (PMC) govern the projects, and they are composed of committers. (Note that every member is, by definition, also a committer.)
   * Various Officers of the corporation, appointed by the board, who set Foundation-wide policies in specific areas (legal, brand, fundraising, etc.)
1. published [bylaws](http://apache.org/foundation/bylaws.html)
1. published [governance](http://apache.org/foundation/governance/)
1. published [project management communities](http://apache.org/foundation/governance/pmcs.html)
1. Strong focus of  [independence](http://community.apache.org/projectIndependence.html) from undue commercial influence.
1. Great focus on [philosophy](http://apache.org/foundation/how-it-works.html#philosophy) to guide the projects
1. Consideration for [confidentiality](http://apache.org/foundation/how-it-works.html#confidential) balanced with public discussions
1. [Incubator](http://apache.org/foundation/how-it-works.html#incubator) for on-boarding of new projects
1. published [code of conduct](http://apache.org/foundation/policies/conduct.html)
   * and [anti-harassment](http://apache.org/foundation/policies/anti-harassment.html) policy
1. Established [roles](http://apache.org/foundation/how-it-works.html#roles)
   *User
   *Developer
   *committer
   *PMC member
   *PMC chair
   *ASF Member
1. Focus on [project management](http://apache.org/foundation/how-it-works.html#management)
1. Can be applied to our data governance and elsewhere
1. [Sponsor](http://www.apache.org/foundation/thanks.html)-backed
   * [Sponsorship Levels](http://www.apache.org/foundation/sponsorship.html)

#### Cons

1. Bootstrapping this type of committee is likely to need outside help
   * We really should reach out to ASF if we go this route
1. Will require an investment of/in local individuals to build out

#### Misc final thoughts

This is likely the model we should look to follow. It will fit very well in a number of ways:

1. We are planning to have our public software projects
1. We are looking to have other cities adopt this software and extend
   * And we would have a natural way to build out a board - get people from across the implementations ( regardless of size )
1. Having a format such as the [how it works](http://apache.org/foundation/how-it-works.html) and encouraging for each project to self-manage has the potential to significantly reduce the over-all burden of any one city / user.

### Debian Social Contract

Copy from [Debian Social Contract](https://www.debian.org/social_contract) page:

Debian, the producers of the Debian system, have created the **Debian Social Contract***. The [Debian Free Software Guidelines (DFSG)](https://www.debian.org/social_contract#guidelines) part of the contract, initially designed as a set of commitments that we agree to abide by, has been adopted by the free software community as the basis of the [Open Source Definition](https://opensource.org/docs/osd).

#### Pros

1. committed to releasing 100% free software
1. Commit to remaining a part of the open source community via contributes back
1. committed to keeping issues public
1. Allow software not specific to their software distribution to be made available via a "non-free" repository
1. Allows for derived works
1. requires updates to a software patch be distributed with un-altered source code and patches applied at build-time
1. includes anti-descrimination against people, groups as well as against fields of endeavor

#### Cons

1. Mostly deals with software licensing and not as strongly on community structure

#### Misc final thoughts

### opensource.org

The opensource.org [Open Source Definition](https://opensource.org/osd) licensing has been derived from [Debian Free Software Guidelines](https://www.debian.org/social_contract#guidelines) document.

#### Pros

1. Pretty much the defacto standard for open source software licensing
1. Allows for software to be distributed in both source and binary form
1. requires updates to the software be distributed via patch files to be applied at build time
1. includes anti-descrimination against people, groups as well as against fields of endeavor

#### Cons

1. This is mostly focused on the licensing of software and less on how to build a community

#### Misc final thoughts

We should look to using the Open Source Definition more around the licensing efforts vs as part of the model organizations / projects.

### OpenStreetMap Foundation

[OpenStreetMap](https://wiki.osmfoundation.org/wiki/Main_Page) (OSM) is an initiative to create and provide free geographic data, such as street maps, to anyone. The OpenStreetMap Foundation is an international not-for-profit organization supporting, but not controlling, the OpenStreetMap Project. It is dedicated to encouraging the growth, development and distribution of free geospatial data and to providing geospatial data for anyone to use and share.

#### Pros

1. The data is shared under the [Open Database License](https://en.wikipedia.org/wiki/Open_Database_License)
1. This is a very established and tested open-source infrastructure for geospatial-specific datasets. Cities around the world already use OSM for navigation and urban planning. As a majority of the data in the Operating System has some form of geospatial element, it seems in our advantage to explore more development of our infrastructure in ways that are compatible with theirs.
1. There are several [tutorials](https://learnosm.org/en/beginner/) on contributing to the data.
1. The OSM Foundation leads several fundraising efforts, and hosts a number of annual regional and international conferences to grow the community.
1. Many for-profit mapping organizations have close connections with the OpenStreetMap community
1. In partnership with Mapbox, [a guide](https://mapbox.gitbooks.io/open-data-openstreetmap/content/) is available to outline how some relationships have already been created between cities and OpenStreetMaps.

#### Cons

1. The content and community moderation is not as mature as other organizations such as [WikiMedia](https://www.wikimedia.org/).

## Recommendations

The recommendations section for now is being written to fill out a powerpoint and is more summary in nature. More will be added here shortly

### From the pptx:

1. Downsides
   * What are the risks and issues?
   * List of downsides with potential ways to mitigate
1. Who might we model after?
   * At least 1 organization to recommend to use as a model

### Who might we model after?

Based on the research outlined in this document as well as the goals of the long-term support we recommend to model after the [Apache Software Foundation](#apache-software-foundation).

#### Pros

1. Started as a foundation to support the [apache](http://httpd.apache.org/) webserver project and has scaled to over [350](https://projects.apache.org/) projects
1. Steady [growth](https://projects.apache.org/statistics.html) year over year
   * Impressive [committer](https://projects.apache.org/timelines.html) activity
1. Focused on building structure to support projects
1. Addresses adding core contributors via a meritocracy - based on contributions of individuals
1. Allows each project to run independent of each other
1. On-boards new projects via an [incubator](http://apache.org/foundation/how-it-works.html#incubator) / mentoring process
1. Less focus on specific languages or technologies
1. Established [roles](http://apache.org/foundation/how-it-works.html#roles)
   * User
   * Developer
   * committer
   * PMC member
   * PMC chair
   * ASF Member
1. Focus on [project management](http://apache.org/foundation/how-it-works.html#management)
1. Can be applied to our data governance and elsewhere
1. [Sponsor](http://www.apache.org/foundation/thanks.html)-backed via [Levels](http://www.apache.org/foundation/sponsorship.html)
1. This model would work very well for our data based needs and use-cases

For the model we have discussed at various points for the NGO / long-term support of this platform we need a good strong foundation. Building something along the lines of the Apache Software Foundation will check a number of the boxes for us. As we gain adoption in other cities, we will gain a number of key elements:

1. Additional sponsorship opportunities
1. Naturally allows for broader diversification of all resources
   * people
   * new contributors to existing projects
   * Opportunity for new committers to core projects
   * new projects based on the needs of a city - giving back to the benefit others
1. We prevent a monoculture

#### Cons ( aka risks )

1. Could be perceived as too heavy of a solution
1. We will have a lot of bootstrapping work to do
1. Initial board / roles will need special attention
   * We want to get the start done right
   * We should consider existing TWG individuals

---

## Preserved from original for now - this needs merged

Who engages the community well?  Who has the best quality and security?  And stuff like that.

Reference issues [#2](https://github.com/SmartColumbusOS/TechnicalWorkingGroup/issues/2) and possibly others

This post from WAY BACK in 2003 has some great stuff in it: [A Group Is Its Own Worst Enemy](http://www.shirky.com/writings/herecomeseverybody/group_enemy.html)

It's long, but it gets down to:
Three Things to Accept
1. You cannot completely separate technical and social issues
2. Members are different than users
3. The core group has rights that trump individual rights in some situations

And Four Things to Design For
1. Handles the user can invest in (stable identity, reputation)
2. A way for there to be members in good standing
3. Some kind of segmentation of capabilities (some barriers to entry)
4. Find a way to deal with scale
