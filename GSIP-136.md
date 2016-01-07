# GSIP 1234 - Title

## Overview

### Proposed By

Jody Garnett

### Assigned to Release

This proposal is for GeoServer 2.9.

### State

* [x] Under Discussion
* [ ] In Progress
* [ ] Completed
* [ ] Rejected
* [ ] Deferred

### Motivation

Niels has been working hard on #1361 which introduces the concept of a [ResourceNotificationDispatcher](https://github.com/NielsCharlier/geoserver/blob/jdbc_resource_store/src/platform/src/main/java/org/geoserver/platform/resource/ResourceNotificationDispatcher.java) and [ResourceNotification](https://github.com/NielsCharlier/geoserver/blob/jdbc_resource_store/src/platform/src/main/java/org/geoserver/platform/resource/ResourceNotification.java).

ResourceNotificationDispatcher is injected into the ResourceStore implementation providing a centralized location to register for all resource change events.

## Proposal

This proposal is a slight modification of the original ResourceStore API and the work Niels has done in #1361.

````
public interface ResourceNotificationDispatcher {
   void addListener(String path, ResourceListener listener);
   void removeListener(String path, ResourceListener listener);
   void changed(ResourceNotification notification)
}
// inject ResourceNotificationDispatcher into ResourceStore during construction
public interface ResourceStore {
   ...
   void addListener(String path, ResourceListener listener);
   void removeListener(String path, ResourceListener listener);
   ...
}
public interface Resource {
   ...
   // adjust javadocs to indicate this is syntatic sugar for calling ResourceStore.addListener
   void addListener( ResourceListener listener);
   // adjust javadocs to indicate this is syntatic sugar for calling ResourceStore.removeListener
   void removeListener( ResourceListener listener);
   ...
}
````

### Feedback

### Backwards Compatibility

This change only adds methods and will not break compatibility.

## Voting

Project Steering Committee:

* Alessio Fabiani
* Andrea Aime
* Ben Caradoc-Davies
* Christian Mueller
* Ian Turton
* Jody Garnett
* Jukka Rahkonen
* Kevin Smith
* Simone Giannecchini 

Committers:

* 

## Links

* [Email Discussion](http://osgeo-org.1560.x6.nabble.com/GSIP-113-ResourceAccessManager-to-Build-Security-Filter-tt5135281.html)
* [Pull Request 123](https://github.com/geoserver/geoserver/pull/123)
* [GeoTools / GeoServer Meeting 2014-04-01 ](http://osgeo-org.1560.x6.nabble.com/GeoTools-GeoServer-Meeting-2014-05-27-tt5142734.html)