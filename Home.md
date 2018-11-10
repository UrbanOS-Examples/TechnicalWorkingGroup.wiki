## Table of contents

* [Background](#background)
* [Model Organizations](#model-organizations)
   * [Qualifications for a "model organization"](#qualifications-for-a-model-organization)
* [Chosen model organizations / projects](#chosen-model-organizations--projects)
   * [Elastic.co](#elasticco)
      * [Pros](#pros)
      * [Cons](#cons)
      * [Misc final thoughts](#misc-final-thoughts)
   * [Redhat - IN PROGRESS](#redhat---in-progress)
      * [Pros](#pros-1)
      * [Cons](#cons-1)
      * [Misc final thoughts](#misc-final-thoughts-1)
   * [<a href="http://apache.org/" rel="nofollow">Apache Software Foundation</a>](#apache-software-foundation)
      * [Pros](#pros-2)
      * [Cons](#cons-2)
      * [Misc final thoughts](#misc-final-thoughts-2)
   * [Google](#google)
      * [Pros](#pros-3)
      * [Cons](#cons-3)
      * [Misc final thoughts](#misc-final-thoughts-3)
   * [[Microsoft](#microsoft)
      * [Pros](#pros-4)
      * [Cons](#cons-4)
      * [Misc final thoughts](#misc-final-thoughts-4)
   * [Hashicorp](#hashicorp)
      * [Pros](#pros-5)
      * [Cons](#cons-5)
      * [Misc final thoughts](#misc-final-thoughts-5)
   * [Docker](#docker)
      * [Pros](#pros-6)
      * [Cons](#cons-6)
      * [Misc final thoughts](#misc-final-thoughts-6)
   * [Debian](#debian)
      * [Pros](#pros-7)
      * [Cons](#cons-7)
      * [Misc final thoughts](#misc-final-thoughts-7)
   * [Fedora](#fedora)
      * [Pros](#pros-8)
      * [Cons](#cons-8)
      * [Misc final thoughts](#misc-final-thoughts-8)
   * [Wikimedia](#wikimedia)
      * [Pros](#pros-9)
      * [Cons](#cons-9)
      * [Misc final thoughts](#misc-final-thoughts-9)
   * [Rust language](#rust-language)
      * [Pros](#pros-10)
      * [Cons](#cons-10)
      * [Misc final thoughts](#misc-final-thoughts-10)
   * [OpenStreetMap Foundation](#openstreetmap-foundation)
      * [Pros](#pros-11)
      * [Cons](#cons-11)
* [Preserved from original for now - this needs merged](#preserved-from-original-for-now---this-needs-merged)

---

## Background

This is currently receiving updates - we are considering this a DRAFT for now.

As part of the endeavor towards developing an open source footprint for the [SmartCity Columbus](https://www.smartcolumbusos.com/) we have asked ourselves a seemingly simple question - How do we plan to interact with the community in the context of open source. Sure we plan to use plenty of open source software components ( [open source](https://opensource.org/), [free software](https://www.fsf.org/about/what-is-free-software) - nit pick for later - reference issue [#1](https://github.com/SmartColumbusOS/TechnicalWorkingGroup/issues/1)).

The Smart Columbus Operating system itself will be built with / around a number of open source software packages. It is certainly likely there will be contributions back to these communities ( pull requests, documentation, filing issues etc ). When it comes to building a community of our own we need to think very hard about what other organizations, communities and even individuals have done. What has worked well, what has not worked, how do the users of these projects perceive.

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
1. Do they have a code of conduct?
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

### Redhat - IN PROGRESS

[Redhat](https://www.redhat.com) has been around for a very long time. What started as an open source [linux distribution](https://en.wikipedia.org/wiki/Red_Hat_Linux) back in 2004 has since grown into a multi-billion dollar company ( most recently being [acquired](https://www.redhat.com/en/partners/red-hat-and-ibm) by [IBM](https://www.ibm.com) ).

Redhat, as a commercial organization, has gone on to [acquire](https://en.wikipedia.org/wiki/Red_Hat#Acquisitions) a number of other companies. A non-exhaustive list:

1. [JBoss](https://en.wikipedia.org/wiki/JBoss_%28company%29)
2. [Gluster](https://en.wikipedia.org/wiki/Gluster)
3. [CentOS](https://en.wikipedia.org/wiki/CentOS)
4. ... lots more

Many(need citation) of these acquisitions have resulted in closed source applications being released under an open source license.

#### Pros

#### Cons

#### Misc final thoughts

### [Apache Software Foundation](http://apache.org/)

We need specific projects which fall under the Apache Software Foundation. It may be better to replace this section with a section each for the projects

#### Pros

#### Cons

#### Misc final thoughts

### Google

We need specific projects which google has launched. It may be better to replace this section with a section each for the projects

#### Pros

#### Cons

#### Misc final thoughts

### [Microsoft

... summary ...

#### Pros

#### Cons

#### Misc final thoughts

### Hashicorp

... summary ...

#### Pros

#### Cons

#### Misc final thoughts

### Docker

... summary ...

#### Pros

#### Cons

#### Misc final thoughts

### Debian

... summary ...

#### Pros

#### Cons

#### Misc final thoughts

### Fedora

... summary ...

#### Pros

#### Cons

#### Misc final thoughts

### Wikimedia

... summary ...

#### Pros

#### Cons

#### Misc final thoughts

### Rust language

... summary ...

#### Pros

#### Cons

#### Misc final thoughts

### OpenStreetMap Foundation

[OpenStreetMap](https://wiki.osmfoundation.org/wiki/Main_Page) (OSM) is an initiative to create and provide free geographic data, such as street maps, to anyone. The OpenStreetMap Foundation is an international not-for-profit organization supporting, but not controlling, the OpenStreetMap Project. It is dedicated to encouraging the growth, development and distribution of free geospatial data and to providing geospatial data for anyone to use and share.

#### Pros

1. The data is shared under the [Open Database License](https://en.wikipedia.org/wiki/Open_Database_License)
1. This is a very established and tested open-source infrastructure for geospatial-specific datasets. Cities around the world already use OSM for navigation and urban planning. As a majority of the data in the Operating System has some form of geospatial element, it seems in our advantage to explore more development of our infrastructure in ways that are compatible with theirs.
1. There are several [tutorials](https://learnosm.org/en/beginner/) on contributing to the data.
1. The OSM Foundation leads several fundraising efforts, and hosts a number of annual regional and international conferences to grow the community.
1. Many for-profit mapping organizations have close connections with the OpenStreetMap community

#### Cons

1. The content and community moderation is not as mature as other organizations such as [WikiMedia](https://www.wikimedia.org/).
---

Preserved from original for now - this needs merged
==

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
