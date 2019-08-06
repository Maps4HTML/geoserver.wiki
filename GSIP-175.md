# GSIP 175 - Promote status-monitoring module from Community to Extension

## Overview

Proposal to promote the community `status-monitoring` module to an extension:
* [Documentation](https://docs.geoserver.org/latest/en/user/community/status-monitoring/index.html)
* [Source code](https://github.com/geoserver/geoserver/tree/master/src/community/status-monitoring)

![Status Monitoring](https://docs.geoserver.org/latest/en/user/_images/gui.png)

### Proposed By

Nuno Oliveira

### Assigned to Release

This proposal is for GeoServer 2.16-RC

### State

* [x] Setup
* [x] Under Discussion
* [ ] In Progress
* [ ] Completed
* [ ] Rejected
* [ ] Deferred

### Motivation

The ``status-monitoring`` community module provides a straightforward access to the server \ VM resources status where GeoServer is running. This is very useful for small or medium installations, which are quite common, that don't have a full featured monitoring system configured. This module also removes the need of having SSH (or other) access to the server \ VM to check the most common resources status (RAM, disk, CPU, etc ...).

This module has been around for a fair amount of time (contributed September 2017), and has been successfully running in several production environments. Library OSHI is used to retrieving system-level information without depending on native libraries or DLLs, relying solely on Apache JNA. Major operating systems (Linux, Windows and MacOX) are supported out of the box. If a specific sensor is no available it will be ignored and listed has ``NOT AVAILABLE``.

## Proposal

To move the community `status-monitoring` module to extension status. The `status-monitoring` module has been a community module for a long time (contributed September 2017), and has been successfully running in several production environments since then.

No other community module or extension offers similar fucntionality.  

At this point, the module already satisfy many of the requirements for promotion:

- [x] The module have at least a "handful" of users: it is installed and running in several production environments, although I cannot produce an evidence of that, apart from the fact that we are investing in promoting it to an official extension and step forward has its maintainer.
- [x] The module have a designated and active maintainer: Nuno Oliveira will be the official maintainer.
- [ ] The module is considered "stable" by the majority of the PSC.
- [x] The module maintains 40% test coverage: The package scores a 96% line coverage with Jacoco.

![JaCoCo Coverage](https://github.com/nmco/wiki-images/blob/master/GSIP-175/status-monitoring-jacoco.png)

- [x] The module has no IP violations.
- [x] The module has a page in the user manual, [Status Monitoring](https://docs.geoserver.org/latest/en/user/community/status-monitoring/index.html)
- [x] The maintainer (Nuno Oliveira) has signed the GeoServer Contributor Agreement.


## Backwards Compatibility

## Feedback

Feedback has focused on renaming to "system" (as monitoring already in use) and adding this to "core" rather than as extension (given its maturity and usefulness):

* System status to gs-main package org.geoserger.systemstatus
* Web classes to gs-web-core package org.geoserver.web.systemstatus
* Rest classes to gs-restconfig package org.geoserver.rest.systemstatus
* Move documentation to configuration/status.rst

## Voting

Project Steering Committee:

* Alessio Fabiani: 
* Andrea Aime: +1 
* Brad Hards: +0
* Ian Turton: +1
* Jody Garnett: +1 pending feedback above
* Jukka Rahkonen: +1
* Kevin Smith: +1
* Simone Giannecchini: +1 

## Links

* [Email Discussion](https://sourceforge.net/p/geoserver/mailman/message/36697152/)
* [Pull Request](https://github.com/geoserver/geoserver/pull/3590)
* [Jira issue](https://osgeo-org.atlassian.net/browse/GEOS-9258)