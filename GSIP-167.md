# GSIP 167 - Log4j Upgrade

## Overview

Review our logging dependencies, part of updating libraries for Java 9 compatibility:

### Proposed By

Jody Garnett

### Assigned to Release

This proposal is for GeoServer 2.14

### State

* [x] Under Discussion
* [ ] In Progress
* [ ] Completed
* [ ] Rejected
* [ ] Deferred

### Motivation

We are using log4j 1 series which has ended, Log4J 2.8.2 and newer is compatible with Java jigsaw.

## Proposal

We are currently using:

* log4j - 1.2.17
* org.slf4j - 1.6.4
* commons-logging - 1.1.1
* "java utility logging" - built into jre

Upgrading to log4j 2 provides:

* XML, JSON, YAML, or Java properties syntax (included nested properties)
* compatibility with log4j 'chainsaw" GUI

For more information https://logging.apache.org/log4j/2.x/manual/configuration.html

### Backwards Compatibility

GeoServer data directory contains named log4j configuration files, these log4j properties files are by their nature brittle and we should not expect to reuse them (they contain the class names of specific appenders which may of changed for log4j 2.x).

When configured with an empty data directory their is a series of "named" log4j property file configurations that are unpacked into the data directory folder.

Using this functionality:
* each time we can detect an old named "built-in" log4j properties file we could replace it with the one baked into the WAR.
* If the user has a custom configuration we will will not be able to load it

For information on configuration migration:

* https://logging.apache.org/log4j/2.x/manual/migration.html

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