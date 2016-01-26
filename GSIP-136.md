# GSIP 136 - Resource Notification Dispatcher

## Overview

Create an **ResourceNotificationDispatcher API**, to inject into the ResourceStore implementation allowing dispatch of event notification to be handled differently for a clustered environment.

### Proposed By

Jody Garnett, Niels Charlier

### Assigned to Release

This proposal is for GeoServer 2.9.

### State

* [x] Under Discussion
* [ ] In Progress
* [ ] Completed
* [ ] Rejected
* [ ] Deferred

### Motivation

Niels has been working hard on JDBCResourceStore, pull request [#1361](https://github.com/geoserver/geoserver/pull/1361), which introduces the concept of a [ResourceNotificationDispatcher](https://github.com/NielsCharlier/geoserver/blob/jdbc_resource_store/src/platform/src/main/java/org/geoserver/platform/resource/ResourceNotificationDispatcher.java) - factoring out event handling from resource storage.

## Proposal

We have two implementations of ResourceStore:

* FileSystemResourceStore - stores resources as files, using a FileSystemWatcher to notice changes to files or directories
* JDBCResourceStore - stores resources as blobs, noticing changes as they are applied via ResourceStore

Right now notification is built into each implementation. The proposal is to create an API **ResourceNotificationDispatcher** to inject into the ResourceStore for management of event notification.

This approach provides:

* A centralized location to register for all resource change events (ResourceStore.addListener / removeListener).
* The implementation of notification is independent of the ResourceStore being used (storage is now orthogonal to event notification).

````
public interface ResourceNotificationDispatcher {
   void addListener(String path, ResourceListener listener);
   void removeListener(String path, ResourceListener listener);
   void changed(ResourceNotification notification);
}
````

The ResourceNotificationDispatcher can be injected into the ResourceStore during construction. We will need a method to access the resulting implementation:

````
public interface ResourceStore {
   ...
   ResourceNotificationDispatcher getResourceNotificationDispatcher();
   ...
}
````

To complete the API we need to adjust the Resource javadocs to be clear ResourceNotificationDispatcher is being used:

````
public interface Resource {
   ...
   /**
    * ..
    * Registers listener with ResourceNotificationDispatcher.
    * 
    * @See ResourceNotificationDispatcher.addListener
    */
   void addListener( ResourceListener listener);
   /**
    * ..
    * Removes listener from ResourceNotificationDispatcher.
    * 
    * @See ResourceNotificationDispatcher.addListener.addListener
    */
   void removeListener( ResourceListener listener);
   ...
}
````

Design notes:

* Email list discussion clarified that listener notification is not recursive (the Java 7 FileSystemWatcher API will only listen to a directory change, rather than recursively listen to sub folders)
* ResourceNotificationDispatcher can take advantage of paths when notifying listeners based on a single Notification, changes to individual files can trigger Directory listener for example
* This proposal uses String paths when managing listeners, Resources are intended to be "Flyweight" objects and delegate to the ResoruceStore add/remove listener methods to take advantage of the single dispatch provided by **ResourceNotificationDispatcher**.

#### ROOT ResourceListener Alternative

The proposal offers an explicit API for event notification, the alternative is to registering a single ResourceListener on data directory root.

````
Resource root = GeoServerResourceLoader.get( Paths.ROOT );
root.addListener( synchronizeResources );
````

Such an alternative would quietly introduce technical debt, providing additional event notifications that must be handled in a consistent order with CatalogChangeEvents to prevent deadlock. See [[Consistent Event Notification]] for more information and additional examples.

Update: Inspecting the code shows that listening to a directory is not recursive - so the proposed alternative above (listening to the ROOT directory would not work).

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