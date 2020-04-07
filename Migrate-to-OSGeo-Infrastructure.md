After many years of support from OpenPlans, OpenGeo, Boundless and then Planet Federal we are now in a position to migrate to OSGeo infrastructure.

# build.geoserver.org

GeoCat has offered to host a jenkins build box for the project.

Contacts: Torben, Juan, Tom

Tasks:

* [ ] Juan: to setup VM and Jenkins
* [ ] Torben: migrate configuration
* [ ] Tom: Transfer domain name to OSGeo

References:

* https://build.geoserver.org/
* https://git.osgeo.org/gitea/GeoServer/geoserver-build.git (requires access)
* [Jenkins build server to replace build.geoserver.org](https://trac.osgeo.org/osgeo/ticket/2411)
* [GEOS-9566](https://osgeo-org.atlassian.net/browse/GEOS-9566)

# repo.boundlessgeo.com

Setting up a Nexus repository at OSGeo to be used for releases, snapshots and docker.

Contacts: Jody, Tom, Regina 

Tasks:

* [x] Regina: Provision server and install Nexus
* [x] Jody: Setup repo.osgeo.org users and groups (login with [OSGeo userid used](https://www.osgeo.org/community/getting-started-osgeo/osgeo_userid/) please)
* [x] Jody: Setup release and snapshot repositories
* [x] Tom: Transfer repo.boundlessgeo.com contents
* [x] Jody: Transfer geotools webdav contents
* [x] Update builds
      
      * GeoTools: [#2863](https://github.com/geotools/geotools/pull/2863) 
      * GeoTools: [#845](https://github.com/GeoWebCache/geowebcache/pull/845) 
      * GeoServer: [#4165](https://github.com/geoserver/geoserver/pull/4165)

* [x] Upload missing gov.nasa:worldwind:jar:0.6, org.beanshell:bsh:jar:2.1b5 and jython:jython:jar:2.5.2 release jars 
* [x] Upload geoscript-py-1.5-SNAPSHOT snapshot jars


Repositories:

* https://repo.osgeo.org/release
* https://repo.osgeo.org/snapshot

GeoServer distribution management:

* https://repo.osgeo.org/geoserver-releases
* https://repo.osgeo.org/geoserver-snapshots

References:
* [#2410 artifact manager to replace download.osgeo.org/webdav/geotools](https://trac.osgeo.org/osgeo/ticket/2410) (OSGeo Trac)
* [Change from webdav to nexus repository](https://github.com/geotools/geotools/wiki/Change-from-webdav-to-nexus-repository) (GeoTools Wiki)
* [GEOT-2425](https://osgeo-org.atlassian.net/browse/GEOT-2425)