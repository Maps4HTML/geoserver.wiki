# GSIP 137 -  ResourceStore Rest API

## Overview

### Proposed By

Niels Charlier

### Assigned to Release

This proposal is for GeoServer 2.9.0 and later

### State

* [x] Under Discussion
* [ ] In Progress
* [ ] Completed
* [ ] Rejected
* [ ] Deferred

### Motivation
Once the data directory has been ported to a jdbcresourcestore, there is no way to manually edit resources and directories in the resource store. Some of the resources can be manipulated through specific rest API's, but not all of them. 

Example of configuration information stored as resources:

   * icons and fonts used during styling
   * projection support files (such as grid sets)
   * templates used for GetFeatureInfo
   * printing templates

## Proposal

### `/resource</path/to/resource>`

   * GET
     - Download a resource (fail if directory)
     - return 200
   * POST
     - Upload a resource, create directories on the fly (fail if exists)
     - return 201
   * PUT
     - Upload a resource, create directories on the fly (overwrite if exists, fail if directory)
     - return 200 (exists) 201 (new)
   * DELETE
     - Delete a resource (fail if directory)
     - return 200

#### Exceptions
   * GET or DELETE for a resource that does not exist
     - return 404
   * GET, POST, PUT or DELETE on directory
     - return 405
   * POST for a resource that exists
     - return 405

### `/dir</path/to/resource>[.<format>]`
---------------------------------
   * GET
     - List contents of directory with metadata. If not a directory, display metadata of single resource. If doesn't exists, return empty list.
     - return 200
     - format HTML (default), XML, JSON
   * POST
     - Upload a zip file as a directory (fail if exists)
     - return 201
   * PUT
     - Upload a zip file as a directory (overwrite recursively if exists)
     - return 200 (exists) 201 (new)
   * DELETE
     - Delete directory recursively (fail if exists but not directory, pass if doesn't exist)
     - return 200

#### Exceptions
   * POST for a resource that exists
     - 405 

### Feedback

* Q: Do we need both a resource and a dir endpoint?

Email Discussion:

* [Proposal: ResourceStore Rest API|http://osgeo-org.1560.x6.nabble.com/Proposal-ResourceStore-Rest-API-tt5244956.html]
* [New REST community module supporting resumable uploads|http://osgeo-org.1560.x6.nabble.com/New-REST-community-module-supporting-resumable-uploads-tt5187967.html] (geoserver-devel)
* [Jdbc resource store|http://osgeo-org.1560.x6.nabble.com/Jdbc-resource-store-tp5216415p5216966.html]
### Backwards Compatibility

This is new functionality, does not apply.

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

