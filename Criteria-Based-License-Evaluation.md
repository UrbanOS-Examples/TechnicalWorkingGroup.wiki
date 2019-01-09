## Draft

Table of Contents

[Purpose](https://github.com/SmartColumbusOS/TechnicalWorkingGroup/wiki/Criteria-Based-License-Evaluation#purpose)\
[Evaluation](https://github.com/SmartColumbusOS/TechnicalWorkingGroup/wiki/Criteria-Based-License-Evaluation#evaluation)\
[Analysis](https://github.com/SmartColumbusOS/TechnicalWorkingGroup/wiki/Criteria-Based-License-Evaluation#analysis)\
[Recommendations](https://github.com/SmartColumbusOS/TechnicalWorkingGroup/wiki/Criteria-Based-License-Evaluation#recommendations)

# Purpose

The purpose of this document is to:
* Evaluate the licenses cited in the [License Models wiki page](https://github.com/SmartColumbusOS/TechnicalWorkingGroup/wiki/Licensing-Models)
based on criteria defined in the [Open Source Licensing Criteria wiki page](https://github.com/SmartColumbusOS/TechnicalWorkingGroup/wiki/Open-Source-Licensing-Criteria).  The initial target for license evaluation is the application software.  As required, additional licensing needs for data, libraries, development tools, configurations, documentation and data will be addressed separately. 
* Analyze the pros and the cons of the licenses that meet the TWG criteria preferences.
* Make Recommendations for the application open source license

# Evaluation
![Criteria Based License Evaluation](https://github.com/SmartColumbusOS/TechnicalWorkingGroup/blob/master/Criteria%20based%20license%20eval.png)

# Analysis

Based on the fact that the TWG has a strong preference for Permissive licenses versus Copyleft and weak Copyleft licenses, GPLv3 and LGPLv3 can be taken out of consideration for the license addressing _application software_, leaving the Apache 2.0 and the MIT licenses.  Below are pros and cons of these licenses remaining in contention.  

## Apache 2.0
### Pros
 * developed by the Apache Software Foundation
 * Used by most ASF projects, so well established
 * Fastest rate of adoption, second in projects only to MIT
 * permissive, and free software approved
 * Compatible with LGPLv3, GPLv3 and Affero GPLv3
 * Explicitly covers patent grant in embedded CLA
### Cons
 * More complex than MIT due to additional restrictions and protections (although some, such as patent grant are required)
 * Not as compatible with other open source licenses as MIT
 * Requires that unmodified parts in derived works keep the Apache License.
 * A modification notice must be made for every licensed file change
 * Conflict with license if trademark grant was required

## MIT
### Pros
 * Most liberal license, virtually no restrictions
 * Used by Ruby, and very popular within that community
 * Most compatible for combining code with other open source libraries
 * Most commonly used license (although Apache is gaining on it)
### Cons
 * Does not explicitly cover patent grant (question for legal whether implicit coverage is good enough)
 * Would not cover trademark restrictions if required

# Recommendations

Apache 2.0 and MIT are the most widely used open source licenses. Both are permissive which is a stated requirement from the TWG.  There are, however, terms and conditions based issues around two criteria making it difficult to say either one is in the clear.

## Patent Grant
* The TWG strong preference is that a patent grant is included to allow users to contribute software that is under patent for anyone to use and to prevent users from initiating litigation over patent infringement.
* The Apache 2.0 license provides these patent grant protections in both the license and the individual and corporate Contributor License Agreement (CLA).  
* MIT does not include a patent grant.  There are a couple of options that might put MIT on the right side of this issue:
  * There is a legal question of whether or not the MIT license's lack of restrictions implies and gives express license inferring a patent grant.  However, even if this was upheld in US courts, what would the legal outcome be in other countries?
  * Facebook moved from the BSD+Patent license to the MIT license in 2018 for the React project (and others) but the Facebook CLA requires contributors to provide a patent grant using the same language as the Apache 2.0 license.  Perhaps adding a patent grant to the CLA would suffice.

## Trademark Grant
* A trademark grant allows the use of trademarks associated with the licensed code or its contributors by a licensee.  At this point, we have not been able to determine the TWG preference for this criteria.
* The Apache 2.0 license restricts the use of trademarks, except as required for reasonable and customary use in describing the origin of the Work and reproducing the content of the NOTICE file.
   * For example, if you use some code in the SmartColumbus OS published under an Apache license in your product, you don’t have permission to pass your project as a “SmartColumbus” product (under its trademark).  However, you might be able to say "powered by SmartColumbus".
* The MIT license has no such restrictions.

The easiest way out of this dilemma would be to get the trademark TWG preference question settled.  If the answer was no to a trademark grant then Apache 2.0 looks attractive.  Otherwise, there is a need to address patent grants in MIT which may not be the firmest of foundations.  
   


