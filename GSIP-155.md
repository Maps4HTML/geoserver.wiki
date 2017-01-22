# GSIP 155 - Core improvements for catalogs with many layers

## Overview

GeoServer catalog optimizations for faster startup, faster runtime, better scalability with many layers.

### Proposed By

Andrea Aime

### Assigned to Release

This proposal is for GeoServer 2.11-beta.

### State

* [x] Under Discussion
* [ ] In Progress
* [ ] Completed
* [ ] Rejected
* [ ] Deferred

### Motivation

The current DefaultCatalogFacade is based on non thread safe data structures that get compromise under concurrent modification, and performs a significant number of linear scans reducing its performance when many layers are configured.
The code reading the configuration from disk is also inefficient, paying a high price if the file system is not caching the information GeoServer needs to read during startup (directory contents, file contents).

## Proposal

GeoServer services and UI typically lookup the catalog either by id (especially during startup) or by resource name (especially during OGC service operation).

The current DefaultCatalogFacade uses different types of data structures to handle catalog infos, in particular:
* A non thread safe multimap for stores and resources, fast to lookup by id, but requiring linear scans to lookup by name
* Concurrent maps keyed by name for workspaces and namespaces, requiring linear scans to lookup by name
* Concurrent copy on write arrays for layers and layer groups, requiring linear scans for all types of access.

Scalable methods to access the catalog (listing by class and filter) are also particularly bad, as they first lookup the entire collection, wrap it in modification proxies, and then filter it, causing much garbage generation in the process.

Looking up a layer by name (typically in WMS) also incurs in two linear scans, first looking up the ResourceInfo by name, and then looking up the layer associated to it.

The DefaultCatalogFacade has been rewritten to leverage a CatalogInfoLookup index class allowing keyed access both by identifier and by name. To reduce maintenance cost and simplify the code the qualified name lookup is replaced by a lookup using a workspace/namespace id and the local name instead (keyed by org.opengis.feature.type.Name).
The layer lookup has also been replaced to perform a single key based request.

File system wise, Resource has been given a ``getContents()`` method returning the full content of a resource as a byte[], which has been implemented using ``java.nio.file.Files.readAllBytes``, significantly faster to read a small file on a cold file system cache. The ``Resource.getType()`` call has also been optimized to make a single system call instead of the 3 ones currently used by the code (this single change reduces the overall startup time on a cold file system cache by 3 times).

## 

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