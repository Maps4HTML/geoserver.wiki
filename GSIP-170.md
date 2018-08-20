# GSIP 170 - Promote SLDService module from Community to Extension

## Overview

Proposal to promote the community `sldservice` module to an extension.

### Proposed By

Mauro Bartolomeoli


### Assigned to Release

This proposal is for GeoServer 2.14.

### State

* [x] Setup
* [x] Under Discussion
* [ ] In Progress
* [ ] Completed
* [ ] Rejected
* [ ] Deferred

### Motivation

SLDservice is a set of web services that can be used to dynamically style vector and raster layers using a classification method.
Its usage has increased recently for a bunch of projects, and we received interest in a regular build by some GeoServer users, so it would be nice to have it as an extension.

## Proposal

To move the community `sldservice` module to extension status.

The sldservice module has been a community module for a long time (at least from 2011). 

At this point, the module already satisfy many of the requirements for promotion:

- [x] The module have at least a "handful" of users: judging by Jira and mailing list activity, the module is used by at least a "handful" of users.
- [x] The module have a designated and active maintainer: Mauro Bartolomeoli has recently improved the service with some PRs and is going to propose more improvements in the future.
- [ ] The module is considered "stable" by the majority of the PSC.
- [x] The module maintains 40% test coverage: The package scores a 41% line coverage with Jacoco.
- [x] The module has no IP violations.
- [x] The module has a page in the user manual, [here](http://docs.geoserver.org/stable/en/user/community/sldservice/index.html)
- [x] The maintainer (Mauro Bartolomeoli) has signed the GeoServer Contributor Agreement.


## Backwards Compatibility

## Feedback

## Voting

Project Steering Committee:

* Alessio Fabiani: +1
* Andrea Aime: +1
* Ben Caradoc-Davies: 
* Brad Hards: +0
* Christian Mueller: 
* Ian Turton: +1
* Jody Garnett: +1
* Jukka Rahkonen: 
* Kevin Smith: +1
* Simone Giannecchini: +1

## Links

* [Email Discussion](http://osgeo-org.1560.x6.nabble.com/Promoting-SLDservice-community-module-to-extension-td5372523.html)
* Pull Request - Coming
* [Jira issue](https://osgeo-org.atlassian.net/browse/GEOS-8897)
