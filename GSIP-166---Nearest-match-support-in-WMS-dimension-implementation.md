# GSIP 166 - Nearest match support in WMS dimension implementation

## Overview

Allow GeoServer to return the closest time/elevation/custom dimension value available, in respect to the requested one.

### Proposed By

Andrea Aime

### Assigned to Release

This proposal is for GeoServer 2.14-beta. A backport to stable might happen, but it's not currently in the plans.

### State

* [x] Under Discussion
* [ ] In Progress
* [ ] Completed
* [ ] Rejected
* [ ] Deferred

### Motivation

## Proposal

GeoServer WMS supports "WMS-T", that is, supports time, elevation and custom dimensions, including listing their values in the capabilities document. 
The implementation right now requires the requested dimension value to be an exact match for a value available in the server, which in turns can cause issues when the default value is not a match (e.g., "current" for time) or when multiple layers are involved in the request, without having synchronized times (e.g. one layer having monthly frequency while another having daily one).

The specification allows to advertise "nearest match", when enabled the layer will use the closest dimension value to the one requested, and return the actual value used as a HTTP header.
This also poses some challenges, as "nearest" does not mean anywhere near the requested value, it just means the closest. This GSIP allows some extended configuration syntax to enable controlled matching, in particular, allowing to match in a given direction (e.g. only in the past) and/or at a given distance (e.g., no more than 1 day away from the requested value).

In particular, the user interface for a layer will have two new entries in the "dimensions" tab:

![Nearest match configuration](https://raw.githubusercontent.com/aaime/images/master/nearestUI.png)

In particular:
* The "Nearest Match" checkbox would enable nearest matching (off by default for backwards compatibility)
* The "Acceptable interval" would control how far away to look for a match, in particular:
  * An empty box would imply no limit
  * A single value would allow a symmetric search in both before/lower and after/higher directions
  * Two values separated by a slash would allow to setup an asymmetric search range , e.g., `P1D/P0D` to search at most one day in the past, but not in the future, '10/20' to search 10 meters below, and up to 20 meters above, in case of elevation. The syntax is obvious for numerical values, for time values it uses the already familiar time period syntax from ISO, already used when setting default values for time (e.g. ``PT1H/PRESENT`` to display by default the last hour of data).

### Backwards Compatibility

## Feedback

## Voting

Project Steering Committee:

* Alessio Fabiani: 
* Andrea Aime: 
* Ben Caradoc-Davies: 
* Brad Hards: 
* Christian Mueller: 
* Ian Turton: 
* Jody Garnett: 
* Jukka Rahkonen: 
* Kevin Smith: 
* Simone Giannecchini:  

## Links

* [Email Discussion](http://osgeo-org.1560.x6.nabble.com/GSIP-1234-discussion-tt5135281.html)
* [Pull Request 123](https://github.com/geoserver/geoserver/pull/123)
* [GeoTools / GeoServer Meeting 2014-04-01 ](http://osgeo-org.1560.x6.nabble.com/GeoTools-GeoServer-Meeting-2016-05-12-tt5142734.html)