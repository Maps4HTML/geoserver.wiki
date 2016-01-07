# GSIP 136 - Resource Notification Dispatcher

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

Niels has been working hard on [#1361](https://github.com/geoserver/geoserver/pull/1361) which introduces the concept of a [ResourceNotificationDispatcher](https://github.com/NielsCharlier/geoserver/blob/jdbc_resource_store/src/platform/src/main/java/org/geoserver/platform/resource/ResourceNotificationDispatcher.java). 

ResourceNotificationDispatcher is injected into the ResourceStore implementation providing a centralized location to register for all resource change events. More importantly by injecting ResourceNotificationDispatcher into a ResourceStore the implementation of notification is independent of the ResourceStore being used (storage is now orthogonal to event notification).

## Proposal

This proposal is a slight modification of the original ResourceStore API and the work Niels has done in #1361.

````
public interface ResourceNotificationDispatcher {
   void addListener(String path, ResourceListener listener);
   void removeListener(String path, ResourceListener listener);
   void changed(ResourceNotification notification);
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

This change only adds methods, and clarifies javadoc behaviour, and will not break compatibility.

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

* [Email Discussion](http://osgeo-org.1560.x6.nabble.com/jdbc-resource-store-platform-additions-td5241558.html)
* [Pull Request 1361](https://github.com/geoserver/geoserver/pull/1361)
* [GeoTools / GeoServer Meeting 2015-12-29](http://osgeo-org.1560.x6.nabble.com/GeoTools-GeoServer-Meeting-2015-12-29-td5243237.html)