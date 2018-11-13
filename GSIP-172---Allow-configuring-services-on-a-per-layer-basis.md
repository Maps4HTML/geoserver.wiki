# GSIP 172 - Allow configuring services on a per layer basis

## Overview

### Proposed By

Andrea Aime

### Assigned to Release

This proposal is for GeoServer 2.15-beta.

### State

* [x] Under Discussion
* [ ] In Progress
* [ ] Completed
* [ ] Rejected
* [ ] Deferred

### Motivation

GeoServer currently automatically publishes layers on all suitable services. In order to selectively publish a layer onto specific services, one has to resort to either GeoFence or a custom security manager.

However, deciding a layer service availability is not always a security matter, in those cases setting up a security system just for that is overly complicated. It would be easier to have this configuration directly in the layer "publishing" tab instead.

## Proposal

UI wise, we are going to add a service selection configuration in the publishing tab of layers:

![Service layer settings](https://raw.githubusercontent.com/wiki/geoserver/geoserver/layer_service_selection.png)

Configuration wise, this is going to be backed by two new properties in the LayerInfo:
* serviceConfiguration, ``boolean``
* disabledServices, ``List<String>``

The first one controls if the service configuration is enabled, and defaults to false, thus defaulting to showing the layer on all services, while the list of disabled services provides the basis for service filter (more on these choices in the backwards compatibility section).

The user interface should only show services meaningful for a given layer, for example, it should avoid listing WCS for vector layers. Other services, like GWC, should not be in the list to start with, since they already have a way to enabled/disable their presence (tile services show up a "gwc" in the service security configuration, in other words, GeoServer sees any tile service as "gwc").

Current services perform that kind of selection by means of accessing the catalog and looking for specific type of resources, hence this knowledge is not generally available.
Also, services are pluggable and it's not possible predict what service makes sense for future services.
As a result, an extension point is going to be added that will vote on the suitability of a service for a given layer:

````
/**
 * Allows to verify is a given layer is suitable for publishing on a given service. A single negative vote will 
 * make the service disappear from the selective service layer UI 
 */
interface ServiceLayerVoter {

   /**
    * Returns true if the services is not considered suitable for the given layer. In case the answer 
    * is unknown by this voter, false will be returned
    */
   boolean hideService(String service, LayerInfo layer);
}
````

### Backwards Compatibility

## Feedback

## Voting

Project Steering Committee:

* Alessio Fabiani: 
* Andrea Aime: 
* Ben Caradoc-Davies: 
* Brad Hards: 
* Ian Turton: 
* Jody Garnett: 
* Jukka Rahkonen: 
* Kevin Smith: 
* Simone Giannecchini:  

## Links

* [Email Discussion](http://osgeo-org.1560.x6.nabble.com/GSIP-1234-discussion-tt5135281.html)
* [Pull Request 123](https://github.com/geoserver/geoserver/pull/123)
* [GeoTools / GeoServer Meeting 2019-03-01 ](http://osgeo-org.1560.x6.nabble.com/GeoTools-GeoServer-Meeting-2019-03-02-tt5142734.html)