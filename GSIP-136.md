# GSIP 136 - Resource Notification Dispatcher

## Overview

Create an **ResourceNotificationDispatcher API**, to inject into the ResourceStore implementation allowing dispatch of event notification to be handled differently for a clustered environment.

### Proposed By

Jody Garnett

### Assigned to Release

This proposal is for GeoServer 2.9.

### State

* [ ] Under Discussion
* [ ] In Progress
* [ ] Completed
* [x] Rejected
* [ ] Deferred

### Motivation

Niels has been working hard on [#1361](https://github.com/geoserver/geoserver/pull/1361) which introduces the concept of a [ResourceNotificationDispatcher](https://github.com/NielsCharlier/geoserver/blob/jdbc_resource_store/src/platform/src/main/java/org/geoserver/platform/resource/ResourceNotificationDispatcher.java) - factoring out event handling from resource storage. 

## Proposal

Create an API **ResourceNotificationDispatcher** to inject into the ResourceStore implementation for management of event notification. 

This provides:

* A centralized location to register for all resource change events (ResourceStore.addListener / removeListener).
* The implementation of notification is independent of the ResourceStore being used (storage is now orthogonal to event notification).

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

This proposal uses String paths when managing listeners, Resources are intended to be "Flyweight" objects and delegate to the ResoruceStore add/remove listener methods to take advantage of the single dispatch provided by **ResourceNotificationDispatcher**.

#### ROOT ResourceListener Alternative

The proposal offers an explicit API for event notification, the alternative is to registering a single ResourceListener on data directory root.

````
Resource root = GeoServerResourceLoader.get( Paths.ROOT );
root.addListener( synchronizeResources );
````

Such an alternative would quietly introduce technical debt, providing additional event notifications that must be handled in a consistent order with CatalogChangeEvents to prevent deadlock. See [[Consistent Event Notification]] for more information and additional examples.

### Feedback

### Backwards Compatibility

This change only adds methods, and clarifies javadoc behaviour, and will not break compatibility.

## Voting

Project Steering Committee:

* Alessio Fabiani: 0
* Andrea Aime: 0
* Ben Caradoc-Davies: +1
* Brad Hards: +1
* Christian Mueller: 0
* Ian Turton: 0
* Jody Garnett: +1
* Jukka Rahkonen: 0
* Kevin Smith: +1
* Simone Giannecchini: 

Committers:

* 

## Links

* [Email Discussion](http://osgeo-org.1560.x6.nabble.com/jdbc-resource-store-platform-additions-td5241558.html)
* [Pull Request 1361](https://github.com/geoserver/geoserver/pull/1361)
* [GeoTools / GeoServer Meeting 2015-12-29](http://osgeo-org.1560.x6.nabble.com/GeoTools-GeoServer-Meeting-2015-12-29-td5243237.html)