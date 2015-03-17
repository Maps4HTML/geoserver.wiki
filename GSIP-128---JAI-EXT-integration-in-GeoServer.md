GSIP 128 - JAI-EXT integration in GeoServer
===========================================

Overview
--------

#### Proposed By

Nicola Lagomarsini, Daniele Romagnoli

#### Assigned to Release

This proposal is for GeoServer 2.8-beta.

#### State

* [x] Under Discussion
* [ ] In Progress
* [ ] Completed
* [ ] Rejected
* [ ] Deferred

Motivation
----------
JAI-EXT is a new project developed by GeoSolutions team of a new Java API for high performance image processing. Our aim is to totally replace all the [JAI](http://www.oracle.com/technetwork/java/javase/tech/jai-142803.html) operations with the new [JAI-EXT](https://github.com/geosolutions-it/jai-ext) ones. The most important feature introduced by JAI-EXT is support for ROI and NoData, which are key points of the GeoSpatial raster data processing.  


Proposal
--------
This proposal has been written as the GeoServer counterpart of the GeoTools related proposal[1]. Below will be described the main changes to the GeoServer code which will be done with this proposal.

### Modification of the JAIInfo class

The JAIInfo class, which contains all the JAI related settings, will be modified in order to 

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


Links
-----
1. [GeoTools JAI-EXT proposal](http://docs.codehaus.org/display/GEOTOOLS/JAI-EXT+integration+in+GeoTools)