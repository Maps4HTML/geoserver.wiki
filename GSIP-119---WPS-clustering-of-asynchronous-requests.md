GSIP 119 - WPS clustering of asynchronous requests
==================================================

Overview
--------

#### Proposed By

Andrea Aime

#### Assigned to Release

GeoServer 2.7.0

#### State

* [x] Being written
* [ ] Under Discussion
* [ ] In Progress
* [ ] Completed
* [ ] Rejected
* [ ] Deferred

Motivation
----------

Most OGC service requests are synchronous and stateless, which makes clustering GeoServer easy services wise, since none of the instances needs to know about what the other nodes in the cluster are up to.

WPS is the notable exception to the rule, it allows asynchronous requests with the following workflow:
* The client submits a Execute request asking for status tracking
* The WPS server returns a callback URL for the status document
* The client polls such URL to get status updates and ultimately to retrieve the results

For the above to work, currently the GeoServer running the request needs to be polled, limiting the usage of WPS asynch requests to clusters that are using sticky sessions, which in turn limits scalability and ability to evenly distribute the load.

Proposal
--------

The proposal aims at breaking the above limitation and allow status requests to be answered from nodes other than the one that's running the request, this demands for a shared repository of process execution status.

Moreover, the nodes need to be able to return the final WPS response, which need to the returned to the status request once all the outputs and the response itself are ready.
The response files can be very large, thus a shared large object store is also needed to handle all of the artifacts associated to a certain process execution

While the status store could be the same as the process artifacts one, we propose to roll two separate interfaces due to the significant difference in access modes and stored object size:
* The status store will store small structured objects (the execution statuses) and will be accessed frequently both in read and write modes
* The artifacts stores will contain potentially very large binary/text files, and will be normally only read and written to once per file.

Overview of the proposed changes
################################

The following diagram shows the proposed changes, please [follow this link for a full resolution image](gsip-119.png)

![image](gsip-119-small.png)

Feedback
--------

Backwards Compatibility
-----------------------

Voting
------

Project Steering Committee:

* Alessio Fabiani
* Andrea Aime 
* Ben Caradoc-Davies
* Christian Mueller
* Gabriel Roldán
* Jody Garnett
* Jukka Rahkonen
* Justin Deoliveira
* Phil Scadden
* Simone Giannecchini

Committers:

* 

Links
-----

* [Email Discussion](http://osgeo-org.1560.x6.nabble.com/GSIP-113-ResourceAccessManager-to-Build-Security-Filter-tt5135281.html)
* [Pull Request 123](https://github.com/geoserver/geoserver/pull/123)
* [GeoTools / GeoServer Meeting 2014-04-01 ](http://osgeo-org.1560.x6.nabble.com/GeoTools-GeoServer-Meeting-2014-05-27-tt5142734.html)