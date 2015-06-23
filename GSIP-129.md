GSIP 129 - Dev Guide Refresh
============================

Overview
--------

#### Proposed By

Jody Garnett

#### Assigned to Release

The live developers guide is based off master, so the sooner we can correct the better :)

#### State

* [x] Under Discussion
* [ ] In Progress
* [ ] Completed
* [ ] Rejected
* [ ] Deferred

Motivation
----------

In reviewing the developers guide a few sections are out of date:

[Community Process](http://docs.geoserver.org/latest/en/developer/policies/community-process.html)
- we have changed from roadmap planning to a time boxed release cycle
- cross link to to [Release Cycle](http://docs.geoserver.org/latest/en/developer/release-schedule/index.html)

[Quickstart](http://docs.geoserver.org/latest/en/developer/quickstart/index.html)
* Update to quickstart to modern branches

[Eclipse Guide](http://docs.geoserver.org/latest/en/developer/eclipse-guide/index.html)
* Correct GEOSERVER_DATA_DIR VM argument example

[Policies and Procedures](http://docs.geoserver.org/latest/en/developer/policies/index.html)
* We can use a section on "responsible disclosure" of security issues

Proposal
--------

Updating the build instructions and quickstart are a casual activity that should be able to proceed without formal change proposal.

Changing the following procedures are subject to review and approval by the PSC:

* Removing the section on roadmap planning
* Adding a section on responsible disclosure
  
  * keep exploit details out of issue report
  * send to developer/PSC privately (just like we do for sample data)
  * be prepared to work with PSC members on a solution
  * if you are unable to communicate in public/issue tracker please contact PSC members privately, or contact OSGeo at info@osgeogeo.org
  * keep in mind PSC members are volunteers and an extensive fix may require fundraising / resources

* We can also take the opportunity to refresh our PSC list based on activity

Feedback
--------

Discussion on reasonable disclosure:

* [Handling of GEOS-7032: Remote File Disclosure](http://osgeo-org.1560.x6.nabble.com/Handling-of-GEOS-7032-Remote-File-Disclosure-tt5212383.html) - concerning [XML External Entity XXE Processing](https://www.owasp.org/index.php/XML_External_Entity_%28XXE%29_Processing) and [GEOS-7032](https://osgeo-org.atlassian.net/browse/GEOS-7032)
* [Handling of a security flaw](http://osgeo-org.1560.x6.nabble.com/Handling-of-a-detected-security-flaw-tt5139395.html#a5139410) - concerning cross site scripting flaw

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

* [GEOS-7054](https://osgeo-org.atlassian.net/browse/GEOS-7054)