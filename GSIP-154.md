# GSIP 154 - Promote YSLD Styling module from Community to Extension

## Overview

Proposal to promote the community YSLD styling module to an extension.

### Proposed By

Torben Barsballe

Matt Kruszewski

### Assigned to Release

This proposal is for GeoServer 2.10.2.

### State

* [x] Under Discussion
* [ ] In Progress
* [ ] Completed
* [ ] Rejected
* [ ] Deferred

### Motivation

To expand GeoServer's styling capabilities and compatibility for the YSLD format.

## Proposal

To move the community YSLD module to extension status.

The YSLD module has been a community module since at least 27/Apr/16 ([GEOS-7520](https://osgeo-org.atlassian.net/browse/GEOS-7520)), following the transfer of the YSLD module into GeoTools. At this point, the module already satisfies many of the requirements for promotion:

- [x] The module has at least a “handful” of users: The module has been the subject of multiple workshops, and judging by Jira and mailing list activity, the module is used by at least a "handful" of users.
- [x] The module has a designated and active maintainer: Kevin Smith is currently the maintainer of the gs-ysld module.
- [ ] The module is considered “stable” by the majority of the PSC.
- [x] The module maintains 40% test coverage: The package scores a 71% line coverage / 60% branch coverage with Cobertura. (An additional test for the getStyle method is forthcoming).
- [x] The module has no IP violations.
- [x] The module has a page in the user manual. The documentation was updated at foss4g 2016 and includes the module's installation, use, and a thorough YSLD reference. There is also a workbook section with more details and examples.
  - [YSLD Styling Manual](http://docs.geoserver.org/latest/en/user/styling/ysld/index.html)
  - [YSLD Styling Workbook](http://docs.geoserver.org/latest/en/user/styling/workshop/ysld/index.html)
- [x] The maintainer (Kevin Smith) has signed the GeoServer Contributor Agreement.


## Backwards Compatibility

## Feedback

## Voting

Project Steering Committee:

* Alessio Fabiani: +1
* Andrea Aime: +1
* Ben Caradoc-Davies: +1
* Brad Hards: 
* Christian Mueller: 
* Ian Turton: 
* Jody Garnett: +1
* Jukka Rahkonen: +1
* Kevin Smith: +1
* Simone Giannecchini: +1  

## Links

* Email Discussion
  * [Discussion of YSLD Promotion (2017-01-20)](https://sourceforge.net/p/geotools/mailman/message/35616453/). (The thread is fragmented on sourceforge; search for the subject line.)
  * [Original Discussion of YSLD community module](https://sourceforge.net/p/geoserver/mailman/message/35034752/)
* Pull Request - Coming
* Jira issue
  * [[GEOS-7939] Promote YSLD community module to extension (GSIP-154)](https://osgeo-org.atlassian.net/browse/GEOS-7939)
* Related issues:
  * [GEOS-7520: Import YSLD as community module](https://osgeo-org.atlassian.net/browse/GEOS-7520)
  * [GEOT-5402: Include YSLD in the default GeoTools build](https://osgeo-org.atlassian.net/browse/GEOT-5402)