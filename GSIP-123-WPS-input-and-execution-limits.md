GSIP 123 - WPS input and execution limits
=========================================

Overview
--------

#### Proposed By

Andrea Aime

#### Assigned to Release

This proposal is for GeoServer 2.7-beta.

#### State

* [x] Under Discussion
* [ ] In Progress
* [ ] Completed
* [ ] Rejected
* [ ] Deferred

Motivation
----------

Allow the administrator to setup resource consumption limits for the WPS protocol.

Proposal
--------

The existing core protocols, WMS/WFS/WCS all allow some sort of resource control to deny execution to requests that are going to require too much resources, or in case it's hard to predict how much time a request will run, to kill those that are CPU bound and took too much time to execute.

We want to provide the same facilities for WPS, on a global and per process basis.

Execution time limits
#####################

A request can invoke one or more processes (chaining) in order to achieve a certain result. Just like in WMS, we want to avoid requests to keep on running if the client is not likely to be waiting for the response anymore, and generally speaking, to avoid excessive CPU usage.

This demands for two separate limits, a synchronous one, linked to the general lifespan of a HTTP connection, and a asynchronous one, which could last for much longer.

These limits are going to be specified at the WPS level, and are going to be enforced by a setup similar to the Dismiss support. Just like the Dismiss support, some processes may be resilient to our attempts to stop them (e.g., processes that do not support progress reporting).

Complex input size limits
#########################

The WPS specification allows to advertise limits to the size of complex inputs supported by the process via a single attribute:

````
<complexType name="SupportedComplexDataInputType">
		<complexContent>
			<extension base="wps:SupportedComplexDataType">
				<annotation>
					<documentation> </documentation>
				</annotation>
				<attribute name="maximumMegabytes" type="integer" use="optional">
					<annotation>
						<documentation>The maximum file size, in megabytes, of this input.  If the input exceeds this size, the server will return an error instead of processing the inputs. </documentation>
					</annotation>
				</attribute>
			</extension>
		</complexContent>
	</complexType>
````

This limit is valid for all mime types associated to the input, regardless of how compact/verbose the input is. The size of a complex input is normally related to how much time it's going to take to retrieve and process it, and sometimes also to the memory footprint of the execution.

The work in the proposal will allow the administrator to setup two limits:
* A global limit at the WPS level for complex inputs
* A detailed limit per process and input, which can override the global limit

Given the GeoServer WPS architecture, it is going to be easy to determine the size of the inputs coming from remote servers and local file system, but hard to compute the one of inputs provided inline, and harder to handle the ones coming from process chaining and internal references to local layers.




Feedback
--------

Backwards Compatibility
-----------------------

Voting
------

Project Steering Committee:

* Alessio Fabiani
* Andrea Aime 
* Ben Caradoc-Davies
* Christian Mueller
* Gabriel Roldán
* Jody Garnett
* Jukka Rahkonen
* Justin Deoliveira
* Phil Scadden
* Simone Giannecchini

Committers:

* 

Links
-----

* [Email Discussion](http://osgeo-org.1560.x6.nabble.com/GSIP-113-ResourceAccessManager-to-Build-Security-Filter-tt5135281.html)
* [Pull Request 123](https://github.com/geoserver/geoserver/pull/123)
* [GeoTools / GeoServer Meeting 2014-04-01 ](http://osgeo-org.1560.x6.nabble.com/GeoTools-GeoServer-Meeting-2014-05-27-tt5142734.html)