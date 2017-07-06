# GSIP 161 - Style Based Layer Groups

## Overview
Extend the LayerGroup model to enable defining LayerGroups by referencing SLD, YSLD or MapBox style using NamedLayers.  This functionality "exists" currently when making WMS requests and referencing external styles using SLD.  This GSIP proposes to promote this capability to "1st class citizenship" by adding a new type of LayerGroup entry that delegates to the Style to get the details on the layers included.
### Proposed By

Torben Barsballe - David Vick

### Assigned to Release

This proposal is for GeoServer 2.13-beta.

### State

* [x] Under Discussion
* [ ] In Progress
* [ ] Completed
* [ ] Rejected
* [ ] Deferred

### Motivation
The ability to reference multiple layers from a single SLD within GeoServer using NamedLayers, while currently supported by using an external style in your WMS request, by tying this functionality into the GeoServer layers handling, makes it more accessible and allows us to reference additional layers within such an SLD.  Additionally, this feature would bring to GeoServer what is already available with the "Sources" property of a MapBox style thereby making GeoServer's implementation of MapBox Style more complete.
## Proposal
* Add a new type of LayerGroup entry that delegates to the Style to get the details on the layers included.
* Make the necessary changes to GeoServer WMS to support this new collection of layers.
* Add support for this new functionality to the GeoServer style editor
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