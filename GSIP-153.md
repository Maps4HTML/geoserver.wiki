# GSIP 153 - "Opaque container" layer group type

## Overview

Add a new layer group mode that does not advertise its contained layer (like "single") while also hiding contained layers from the WMS capabilities document.

### Proposed By

Andrea Aime

### Assigned to Release

This proposal is for GeoServer 2.11-beta (with an intention to backport to 2.10.x in due time).

### State

* [x] Under Discussion
* [ ] In Progress
* [ ] Completed
* [ ] Rejected
* [ ] Deferred

### Motivation

The current layer groups mode do not allow to setup a un-divisible basemap layer, that is, one that groups multiple layers in a way that cannot be taken apart by the client.

Here are the current layer group modes, with their behavior in public and secured mode (accounting for the work done in [[GSIP-145]]):

|Mode|Public behavior|Restricted behavior|
|---|---|---|
|*Single*|Looks like a stand-alone layer, can be requested directly and acts as an alias for a layer list. Layers are also visible at root level|Does not control layer access at all|
|*Named tree*|Contained layers are visible as children in the capabilities document, the name can be used as a shortcut to request all layers.|Restricting access to the group restricts also the contained layers, unless another "tree" group allows access to the same layer|
|*Container tree*|Same as "named tree", but does not have a name published in the capabilities document and thus cannot be requested directly|Same as "named tree"   |
|*Earth observation tree*|Same as "named tree", but has a special layer configured that will be returned if the group is called by name, instead of the layers contained in it.|Same as "named tree"|

## Proposal

Add a new layer group mode, called "Opaque container", that is designed to hide the layers contained in it.

|Mode|Public behavior|Restricted behavior|
|---|---|---|
|*Opaque container*|The group is published as a stand alone layer in the capabilities tree, the layers in it are not showing up in the capabilities document unless also contained in a "tree" group type. This makes the layers effectively "non advertised".|If the group access is restricted, the layers contained in it are also restricted, unless also contained in another group allowing access to them.|

Email / Meeting discussion has resulted in the following breakdown of LayerGroup functionality:

### Backwards Compatibility

This is a new layer group type, so there is no backwards compatibility issue.

The name "opaque container" has some overlap of meaning with map transparency, resulting in a discussion of layer group mode naming consistency.

| Layer Group            | Named | Contains Children | Lists Children | Access           |
|------------------------|-------|-------------------|----------------|------------------|
| Single                 | named |                   | n/a            | n/a              |
| Named Tree             | named | contains children | lists children | restricts access |
| Container Tree         |       | contains children | lists children | restricts access |
| Earth Observation Tree | named | contains children | lists children | restricts access |
| Opaque Container       | named | contains children | no             | n/a              |

## Feedback

## Voting

Project Steering Committee:

* Alessio Fabiani: +1
* Andrea Aime: +1
* Ben Caradoc-Davies: +1
* Brad Hards: +1
* Christian Mueller: +1
* Ian Turton: +1
* Jody Garnett: 
* Jukka Rahkonen: 
* Kevin Smith: +1
* Simone Giannecchini: +1

## Links

* [Email Discussion](http://osgeo-org.1560.x6.nabble.com/GSIP-153-opaque-con)

<!--- 
* [Pull Request 123](https://github.com/geoserver/geoserver/pull/123)
* [GeoTools / GeoServer Meeting 2014-04-01 ](http://osgeo-org.1560.x6.nabble.com/GeoTools-GeoServer-Meeting-2016-05-12-tt5142734.html) 
-->