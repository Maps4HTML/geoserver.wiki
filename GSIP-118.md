GSIP 118 - Use OSGeo Corporate/Individual License
=================

Overview
--------

#### Proposed By

Jody Garnett

#### Assigned to Release

This proposal is for GeoServer 2.6.

#### State

* [x] Under Discussion (replaces [GSIP-118](GSIP-118) )
* [x] In Progress
* [x] Completed: [GEOS-6649](https://jira.codehaus.org/browse/GEOS-6649)
* [ ] Rejected
* [ ] Deferred 

Motivation
----------

The [developers guide](http://docs.geoserver.org/stable/en/developer/policies/committing.html) provides a [assignment_agreement.pdf](http://docs.geoserver.org/stable/en/developer/_downloads/assignment_agreement.pdf) which we ask new contributors to sign.

By following the text of the Apache Foundation [Individual Contributor License Agreement](http://www.apache.org/licenses/icla.txt) and [Corporate CLA](http://www.apache.org/licenses/cla-corporate.txt) it is much easier for organisations to review the terms and conditions, often alleviating the need for independent legal council.

We have also had a bit of a communication chore requesting license conformation from OpenPlans. With this in mind the Open Source Geospatial Foundation is presented as an alternative. 

:white_check_mark: OpenPlans has been contacted and is willing to transfer the codebase to OSGeo.

Proposal
--------

1. Add an agenda item to the OSGeo board and ensure they are aware of the plan
2. :white_check_mark: Ask OpenPlans to sign a corporate_contributor.txt listing GeoServer in schedule B
3. Update the developers guide license information
4. Update http://geoserver.org/license/
5. Ask OSGeo secretary to compare list of GeoServer committers on GitHub to license agreements on hand. Contacting individuals as needed to request paperwork.
6. Update the headers, should be possible with single search and replace as we have a clear cut-over point

References:

* [GEOS-6649](https://jira.codehaus.org/browse/GEOS-6649)
* [Board Meeting 2014-08-14](http://wiki.osgeo.org/wiki/Board_Meeting_2014-08-14)
* [OSGeo Licenses page](http://www.osgeo.org/content/foundation/legal/licenses.html) See [corporate_contributor.txt](http://www.osgeo.org/sites/osgeo.org/files/Page/corporate_contributor.txt) and [individual_contributor.txt](http://www.osgeo.org/sites/osgeo.org/files/Page/individual_contributor.txt) 
* [Apache Licenses page](http://www.apache.org/licenses/) - See [icla.txt](http://apache.org/licenses/icla.txt) and [cla-corporate.txt](http://apache.org/licenses/cla-corporate.txt)
* [Coding Style - GeoTools](http://docs.geotools.org/latest/developer/conventions/code/style.html)

Example of proposed header change:

````
/* GeoServer - http://geoserver.org
 * 
 * Copyright (c) 2014 Open Source Geospatial Foundation (OSGeo)
 * Copyright (c) 2001 - 2011 OpenPlans
 * 
 * This code is licensed under the GPL 2.0 license, available at the root
 * application directory.
 */
````

For more information on header management see [Expectations and Examples](Expectations and Examples).
Feedback
--------

OpenPlans staff have been contacted in this respect and are supportive of the change.

This is also an opportunity to review documentation for existing contributors.

Backwards Compatibility
-----------------------

No compatibility issues, license remains the same.

Voting
------

Project Steering Committee:

* Alessio Fabiani: 
* Andrea Aime: +1 
* Ben Caradoc-Davies: +1
* Christian Mueller: +1
* Gabriel Roldán: +1
* Jody Garnett: +1
* Jukka Rahkonen: +1
* Justin Deoliveira: +1
* Phil Scadden: +1
* Simone Giannecchini: +1

Committers:

* 

Links
---------

* [Update on Apache Style Contributor Agreement(email)](http://osgeo-org.1560.x6.nabble.com/Update-on-Apache-Style-Contributor-Agreement-GSIP-116-GSIP-118-tt5154282.html)
* http://www.osgeo.org/content/foundation/legal/licenses.html