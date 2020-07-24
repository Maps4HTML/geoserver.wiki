# GSIP 192 - Official GeoServer Docker Image

## Overview

This is a proposal to create and provide an official docker image for GeoServer.

### Proposed By

Nils Bühner - buehner@terrestris.de

### Assigned to Release

Not assigned to a certain release.

### State

* [x] Under Discussion
* [ ] In Progress
* [ ] Completed
* [ ] Rejected
* [ ] Deferred

### Motivation

Many people ask for an "official" docker image of the GeoServer and there are many images available, but none of them is "official" (even though there is a [repository](https://github.com/geoserver/docker) prepared).

Here is a sample list of images that already exist:

* kartoza/geoserver [[hub.docker]](https://hub.docker.com/r/kartoza/geoserver/) - [[github]](https://github.com/kartoza/docker-geoserver)
* boonen/geoserver [[hub.docker]](https://hub.docker.com/r/boonen/geoserver) - [[github]](https://github.com/boonen/docker-geoserver)
* geonode/geoserver [[hub.docker]](https://hub.docker.com/r/geonode/geoserver) - [[github]](https://github.com/GeoNode/geoserver-docker)
* geosolutionit/geoserver [[hub.docker]](https://hub.docker.com/r/geosolutionsit/geoserver) - [[github]](https://github.com/geosolutions-it/docker-geoserver)
* oscarfonts/geoserver [[hub.docker]](https://hub.docker.com/r/oscarfonts/geoserver) - [[github]](https://github.com/oscarfonts/docker-geoserver)
* camptocamp/geoserver [[hub.docker]](https://hub.docker.com/r/camptocamp/geoserver) - [[github]](https://github.com/camptocamp/docker-geoserver)
* terrestris/geoserver [[hub.docker]](https://hub.docker.com/r/terrestris/geoserver) - [[github]](https://github.com/terrestris/docker-geoserver)

and more...

## Proposal

The image should be based on an [official tomcat docker image](https://hub.docker.com/_/tomcat) (ubuntu baseline) and match the GeoServers's [production use instructions](https://docs.geoserver.org/stable/en/user/production/index.html).

In particular, at least the following should be implemented:

* Use of Oracle JRE 8
  * maybe with on option for Java 11 for versions > v2.15.x ([see here](https://docs.geoserver.org/stable/en/user/production/java.html))
  * option to control tomcat version?
* Use of specific JVM startup parameters ([see here](https://docs.geoserver.org/stable/en/user/production/container.html))
* Use an external data directory (but provide a minimal default)
* Enable the [marlin rasterizer](https://docs.geoserver.org/stable/en/user/production/container.html#enable-the-marlin-rasterizer)
* Support for CORS ([see here](https://github.com/kartoza/docker-geoserver#build-with-cors-support))
* Use environment variables to install extensions "at runtime" before starting the tomcat/geoserver. ([see here](https://github.com/kartoza/docker-geoserver/blob/master/scripts/setup.sh))
* Provide a way to configure JNDI connections in the tomcat ([see here](https://github.com/boonen/docker-geoserver/blob/master/assets/confd/templates/context.xml.tmpl))


### Backwards Compatibility

During development, it should be checked to what extent a backward compatibility with older GeoServer versions can be achieved.

### Building/Releasing

Start off manually.

Provide pre-built images at https://hub.docker.com/u/geoserver/geoserver.

At the end of the day: Build at http://build.geoserver.org/

## Feedback

## Voting

Project Steering Committee:

* Alessio Fabiani:
* Andrea Aime:
* Ian Turton:
* Jody Garnett:
* Jukka Rahkonen:
* Kevin Smith:
* Simone Giannecchini:
* Torben Barsballe:
* Nuno Oliveira:

## Links

* [GeoServer PMC meeting - 2020-06-23](http://osgeo-org.1560.x6.nabble.com/GT-GS-PMS-meeting-2020-06-23-meeting-notes-td5440720.html)
* [GeoServer PMC meeting - 2019-09-17](http://osgeo-org.1560.x6.nabble.com/GeoTools-GeoServer-PMC-meeting-2019-09-17-td5416490.html)
* [Email Discussion](http://osgeo-org.1560.x6.nabble.com/Proposal-for-official-GeoServer-Docker-image-td5440818.html)
