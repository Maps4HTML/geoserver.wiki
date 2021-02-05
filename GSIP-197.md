# GSIP 197 - Promote WPS-JDBC to extension status

## Overview

Promote the WPS-JDBC community module to extension status

### Proposed By

Andrea Aime

### Assigned to Release

This proposal is for GeoServer 2.19.0

### State

* [x] Under Discussion
* [ ] In Progress
* [ ] Completed
* [ ] Rejected
* [ ] Deferred

### Motivation

The [WPS JDBC](https://docs.geoserver.org/latest/en/user/community/wps-jdbc/index.html) community module provides
an implementation of the [ProcessStatusStore](https://github.com/geoserver/geoserver/blob/6e9e25c0c7cdda9ada9f33f8255130d3afc76801/src/extension/wps/wps-core/src/main/java/org/geoserver/wps/ProcessStatusStore.java#L16) extension point, allowing to store the state of asynchronous WPS requests on relational databases, in particular, those for which a JDBCDataStore implementation is available.

The module does not have GUI configuration, but as it is common for many extensions, relies on a property file with the connection parameters.

## Proposal

The GeoServer module contains the full functionality of the plugin.

Also, [the module already has documentation](https://docs.geoserver.org/latest/en/user/community/wps-jdbc/index.html).

Actions needed for graduation:

* Moving the module from community to extension in the build system.
* Cleaning up eventual QA failures
* Updating the website template to make the extension available.
* Updating the pom.xml contact information.
* Updating documentation location, remove eventual warnings related to community status.

### Extension status requirements

The developers guide lists [several requirements](https://docs.geoserver.org/latest/en/developer/policies/community-modules.html#id2) for community modules graduating to an extension:

1. The module has at least a “handful” of users

   * GeoSolutions has been using this module on a number of installations, whenever the ``wps-hazelcast`` plugin was not suitable, either due to absence of multicast support, or lack of predictability of the IPs for the GeoServer nodes.

2. The module has a designated and active maintainer

   * [x] Andrea Aime (GeoSolutions) is willing to act in this capacity, with Ian Turton, the original module developer, acting as co-maintainer.

3. The module is considered “stable” by the majority of the PSC

   * [x] The module has been unchanged and working for several releases.

4. The module maintains 40% test coverage

   * [x] Module has 78% test coverage as reported by Jacoco

5. The module has no IP violations

   * [x] Module was fully written and maintained by GeoSolutions personnel.

6. The module has a page in the user manual

   * [x] [It does indeed](https://docs.geoserver.org/latest/en/user/community/wps-jdbc/index.html)

7. The maintainer has signed the GeoServer Contributor Agreement

   * [x] OSGeo CLA signed


## Voting

Project Steering Committee:

* Alessio Fabiani: +1
* Andrea Aime: +1
* Ian Turton: +1
* Jody Garnett: 
* Jukka Rahkonen: 
* Kevin Smith: 
* Simone Giannecchini:  +1
* Torben Barsballe: 
* Nuno Oliveira: 

## Links

* [GEOS-9888](https://osgeo-org.atlassian.net/browse/GEOS-9888)