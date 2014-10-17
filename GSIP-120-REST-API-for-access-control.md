GSIP 120 - REST API for access control
======================================

Overview
--------

#### Proposed By

Christian Mueller

#### Assigned to Release

GeoServer 2.7.0

#### State

* [x] Under Discussion
* [ ] In Progress
* [ ] Completed
* [ ] Rejected
* [ ] Deferred

Motivation
----------

Give a possibility to configure access control with a REST API.

Proposal overview
-----------------

GeoServer uses three Java property files to store access control rules.

* layers.properties for access control rules for individual layers
* services.properties for access control rules for services
* rest.properties for access control rules for REST requests

Those three files are managed by the admin GUI. This proposal is about adding a REST API for reading,adding,modifying and deleting access control rules.

Detailed presentation of changes
--------------------------------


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



