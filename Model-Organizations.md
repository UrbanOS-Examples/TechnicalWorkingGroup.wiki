* [Background](#background)
* [Model Organizations](#model-organizations)
   * [Qualifications for a "model organization"](#qualifications-for-a-model-organization)
* [Chosen model organizations / projects](#chosen-model-organizations--projects)
   * [<a href="https://www.elastic.co/" rel="nofollow">Elastic.co</a>](#elasticco)
      * [Pros](#pros)
      * [Cons](#cons)
      * [Misc final thoughts](#misc-final-thoughts)
   * [<a href="https://www.redhat.com/en/open-source/red-hat-way" rel="nofollow">Redhat</a> - IN PROGRESS](#redhat---in-progress)
      * [Pros](#pros-1)
      * [Cons](#cons-1)
      * [Misc final thoughts](#misc-final-thoughts-1)
   * [<a href="http://apache.org/" rel="nofollow">Apache Software Foundation</a>](#apache-software-foundation)
      * [Pros](#pros-2)
      * [Cons](#cons-2)
      * [Misc final thoughts](#misc-final-thoughts-2)
   * [<a href="https://opensource.google.com/" rel="nofollow">Google</a>](#google)
      * [Pros](#pros-3)
      * [Cons](#cons-3)
      * [Misc final thoughts](#misc-final-thoughts-3)
   * [<a href="https://opensource.microsoft.com/resources/" rel="nofollow">Microsoft</a>](#microsoft)
      * [Pros](#pros-4)
      * [Cons](#cons-4)
      * [Misc final thoughts](#misc-final-thoughts-4)
   * [<a href="https://www.hashicorp.com/" rel="nofollow">Hashicorp</a>](#hashicorp)
      * [Pros](#pros-5)
      * [Cons](#cons-5)
      * [Misc final thoughts](#misc-final-thoughts-5)
   * [<a href="https://www.docker.com/" rel="nofollow">Docker</a>](#docker)
      * [Pros](#pros-6)
      * [Cons](#cons-6)
      * [Misc final thoughts](#misc-final-thoughts-6)
   * [<a href="https://www.debian.org/" rel="nofollow">Debian</a>](#debian)
      * [Pros](#pros-7)
      * [Cons](#cons-7)
      * [Misc final thoughts](#misc-final-thoughts-7)
   * [<a href="https://getfedora.org/" rel="nofollow">Fedora</a>](#fedora)
      * [Pros](#pros-8)
      * [Cons](#cons-8)
      * [Misc final thoughts](#misc-final-thoughts-8)
   * [<a href="https://www.wikimedia.org/" rel="nofollow">Wikimedia</a>](#wikimedia)
      * [Pros](#pros-9)
      * [Cons](#cons-9)
      * [Misc final thoughts](#misc-final-thoughts-9)
   * [<a href="https://www.rust-lang.org/en-US/" rel="nofollow">Rust</a> language](#rust-language)
      * [Pros](#pros-10)
      * [Cons](#cons-10)
      * [Misc final thoughts](#misc-final-thoughts-10)
   * [<a href="https://wiki.osmfoundation.org/wiki/Main_Page" rel="nofollow">OpenStreetMap</a> Foundation](#openstreetmap)
      * [Pros](#pros-11)
      * [Cons](#cons-11)
      * [Misc final thoughts](#misc-final-thoughts-11)
* [Preserved from original for now - this needs merged](#preserved-from-original-for-now---this-needs-merged)

## Background

This is currently receiving updates - we are considering this a DRAFT for now.

As part of the endeavor towards developing an open source footprint for the [SmartCity Columbus](https://www.smartcolumbusos.com/) we have asked ourselves a seemingly simple question - How do we plan to interact with the community in the context of open source. Sure we plan to use plenty of open source software components ( [open source](https://opensource.org/), [free software](https://www.fsf.org/about/what-is-free-software) - nit pick for later - reference issue [#1](https://github.com/SmartColumbusOS/TechnicalWorkingGroup/issues/1)).

The Smart Columbus Operating system itself will be built with / around a number of open source software packages. It is certainly likely there will be contributions back to these communities ( pull requests, documentation, filing issues etc ). When it comes to building a community of our own we need to think very hard about what other organizations, communities and even individuals have done. What has worked well, what has not worked, how do the users of these projects perceive.

We have taken what felt like the right approach towards this end. We have opened up a github [repo](https://github.com/SmartColumbusOS/TechnicalWorkingGroup) along with a number of [issues](https://github.com/SmartColumbusOS/TechnicalWorkingGroup/issues) to discuss the various aspects. This document is intended to combine the points as discussed in issue [#2](https://github.com/SmartColumbusOS/TechnicalWorkingGroup/issues/2) around Model Organizations - we strongly encourage you to review the comments in this issue. With this said, the wiki document is intended to be a [living document](https://en.wikipedia.org/wiki/Living_document) - just because we discussed something a particular way ( or did not mention something in the issue ) does not intend to imply we are done. This document **should** continue to be maintained as our project continues. Things change and that should be **a good thing**.

## Model Organizations

### Qualifications for a "model organization"

What is it that would make for a good role model? We should not look just at what was done well. We must also consider what has not gone well - there are still things ( likely more ) to learn.

The order of these rules is not necessarily ordered - certainly could be.

1. We must always welcome feedback
  * Reference [The three ways](https://itrevolution.com/the-three-ways-principles-underpinning-devops/) as discussed in [The Phoenix Project](https://itrevolution.com/book/the-phoenix-project/) - the second way.
  * Issues
  * Pull Requests
  * Email / other
  * Forum / Slack?
1. Communicate Roadmap
  * All application / project features must be publicly visible
  * The projects coming from the Smart Columbus OS should have a clearly defined roadmap
  * The community, to a certain degree, should have input on this roadmap
    * Will be difficult to address a number of different issues
      1. Feature not needed by project owners
      1. Similarity to in-progress work but conflicting direction, code etc
      1. Too difficult to integrate
      1. ... etc not necessary to enumerate all scenarios here / now
1. Clearly licensed
  * This is being discussed in greater detail in issue [#3](https://github.com/SmartColumbusOS/TechnicalWorkingGroup/issues/3)
1. All issues related to each project is public
  * This could be via github issues or some other issue tracker
  * **Full** transparency is a must to build / maintain trust
1. Provide clear and concise documentation
  * Full documentation of any / all features
  * Clear and accurate code / api documentation
    * Preferably auto-generated as part of the build / release process
  * implementation, administrative and operational documentation
    * May not always be appropriate
    * Document usage of tools etc
1. Maintain Contributors for each project
  * Contributors.md in the code repo
  * Release notes reference
  * ... etc
1. We must clearly convey a process for contribution
  * This is being discussed in greater detail in issue [#4](https://github.com/SmartColumbusOS/TechnicalWorkingGroup/issues/4)
1. We should weigh having a code of conduct
  * There is reasonable concern this could deter contributors
  * This is being discussed in greater detail in issue [#5](https://github.com/SmartColumbusOS/TechnicalWorkingGroup/issues/5)
1. We should weigh having a Contributor License Agreement
  * This is being discussed in greater detail in issue [#6](https://github.com/SmartColumbusOS/TechnicalWorkingGroup/issues/6)

## Chosen model organizations / projects

Please take these as they are intended - an honest view without bias and with the goal of educating ourselves to be better stewards to build a great open source community. The list of organizations / projects below are for reference and to inform ourselves of what to do, what not to do and things to watch out for to keep the environment healthy and inclusive.

### [Elastic.co](https://www.elastic.co/)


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
  * [elasticsearch](https://github.com/elastic/elasticsearch/graphs/contributors) has 1107 at this time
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

### [Redhat](https://www.redhat.com/en/open-source/red-hat-way) - IN PROGRESS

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

### [Google](https://opensource.google.com/)

We need specific projects which google has launched. It may be better to replace this section with a section each for the projects

#### Pros

#### Cons

#### Misc final thoughts

### [Microsoft](https://opensource.microsoft.com/resources/)

... summary ...

#### Pros

#### Cons

#### Misc final thoughts

### [Hashicorp](https://www.hashicorp.com/)

... summary ...

#### Pros

#### Cons

#### Misc final thoughts

### [Docker](https://www.docker.com/)

... summary ...

#### Pros

#### Cons

#### Misc final thoughts

### [Debian](https://www.debian.org/)

... summary ...

#### Pros

#### Cons

#### Misc final thoughts

### [Fedora](https://getfedora.org/)

... summary ...

#### Pros

#### Cons

#### Misc final thoughts

### [Wikimedia](https://www.wikimedia.org/)

... summary ...

#### Pros

#### Cons

#### Misc final thoughts

### [Rust](https://www.rust-lang.org/en-US/) language

... summary ...

#### Pros

#### Cons

#### Misc final thoughts

### [OpenStreetMap](https://wiki.osmfoundation.org/wiki/Main_Page) Foundation

OpenStreetMap (OSM) is an initiative to create and provide free geographic data, such as street maps, to anyone. The OpenStreetMap Foundation is an international not-for-profit organization supporting, but not controlling, the OpenStreetMap Project. It is dedicated to encouraging the growth, development and distribution of free geospatial data and to providing geospatial data for anyone to use and share.

#### Pros

1. The data is shared under the [Open Database License](https://en.wikipedia.org/wiki/Open_Database_License)
1. This is a very established and tested open-source infrastructure for geospatial-specific datasets. Cities around the world already use OSM for navigation and urban planning. As a majority of the data in the Operating System has some form of geospatial element, it seems in our advantage to explore more development of our infrastructure in ways that are compatible with theirs.
1. There are several [tutorials](https://learnosm.org/en/beginner/) on contributing to the data.
1. The OSM Foundation leads several fundraising efforts, and hosts a number of annual regional and international conferences to grow the community.
1. Many for-profit mapping organizations have close connections with the OpenStreetMap community

#### Cons

1. The content and community moderation is not as mature as other organizations such as [WikiMedia](https://www.wikimedia.org/).

#### Misc final thoughts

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
