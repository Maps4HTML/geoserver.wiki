# GSIP 193 - Promote GWC-S3 to extension

## Overview

The GWC S3 blobstore has been used for cloud deploys in a while, it's time to make it officially supported.

### Proposed By

Andrea Aime

### Assigned to Release

This proposal is for GeoServer 2.19.0

### State

* [x] Under Discussion
* [ ] In Progress
* [ ] Completed
* [ ] Rejected
* [ ] Deferred

### Motivation

As more deploys target the cloud, it becomes important to have supporting modules available 
as officially supported extensions. GWC S3 blobstore has been used in a number of production sites so far, so it's an obvious choice for supported status.

## Proposal

The GeoServer module only contains a web UI to configure the blobstore, the actual machinery is in GWC already and [part of the released WAR file](https://github.com/GeoWebCache/geowebcache/blob/master/geowebcache/web/pom.xml#L82).

Alos, [the module already has documentation](https://docs.geoserver.org/latest/en/user/community/gwc-s3/index.html).

Actions needed for graduation:

* Moving the module from community to extension in the build system.
* Updating the website template to make the extension available.
* Updating the pom.xml contact information.
* Updating documentation location, remove warnings related to community status.

### Backwards Compatibility

No backwards compatibility concerns are known.

## Feedback

## Voting

Project Steering Committee:

* Alessio Fabiani:
* Andrea Aime:
* Ian Turton:
* Jody Garnett:
* Jukka Rahkonen:
* Kevin Smith:
* Simone Giannecchini:
* Torben Barsballe:
* Nuno Oliveira:

## Links

* [Email Discussion](http://osgeo-org.1560.x6.nabble.com/GSIP-1234-discussion-tt5135281.html)
* [Pull Request 123](https://github.com/geoserver/geoserver/pull/123)
* [GeoTools / GeoServer Meeting 2019-03-01 ](http://osgeo-org.1560.x6.nabble.com/GeoTools-GeoServer-Meeting-2019-03-02-tt5142734.html)
