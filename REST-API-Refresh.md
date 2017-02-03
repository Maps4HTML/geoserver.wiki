# REST API

The REST API for GeoServer is popular, but not well maintained, collecting a large number of outstanding bugs. Many of these complain about functionality and lack of documentation. The large number of bugs (API called correctly but produced an error) may be producing more requests for documentation (developer assumed they called it incorrectly, and asks for improved documentation with an example that works).

Internally the REST API is written using an early java library called "restlet" (http://restlet.com/). There is a desire to migrate to spring rest api which is annotation driven and better supported. The risk in performing a migration to Spring MVC is introducing more bugs than are fixed. This is somewhat offset by having a larger pool of developers familiar with the codebase and the technologies used.
Rough plan:

* Create a rest-ng module (alongside existing rest, restconfig, importer-rest, ....)

  * Module based on Spring MVC - see simple  [PrjController.java](https://github.com/boundlessgeo/suite/blob/master/geoserver/webapp/src/main/java/com/boundlessgeo/geoserver/api/controllers/ProjController.java) example and complex [LayerController.java](https://github.com/boundlessgeo/suite/blob/master/geoserver/webapp/src/main/java/com/boundlessgeo/geoserver/api/controllers/LayerController.java) example.
  * Set up converters/encoders for resources

* Migrate restconfig functionality
* Migrate importer-rest functionality
* resource-rest-api
* rest-upload
* Audit functionality against GUI
** shortlist missing functionality for proposal and implementation (examples recalculate feature type columns, rest layer bounds from SRS boudns, ...)
* Test cases should remain unchanged 
* Documentation
** Set up documentation team operating concurrently, capturing each resource as it is completed
** Go for a resource description, json and xml example, example of each kind of request (GET, PUT, POST, DELETE) as appropriate. See [mapbox example](https://www.mapbox.com/api-documentation/?language=cURL#styles) and [example](https://github.com/boundlessgeo/suite/wiki/Layers-API boundless).
** Consider auto generating example output from test case (see [spring-restdocs](https://projects.spring.io/spring-restdocs/) )

This activity will require quite a bit of people (all hands on deck).

Reference:

* [Searching for REST](https://osgeo-org.atlassian.net/issues/?jql=project%20%3D%20GEOS%20AND%20status%20%3D%20Open%20AND%20component%20%3D%20REST)
* [Searching for Module](https://osgeo-org.atlassian.net/issues/?jql=project%20%3D%20GEOS%20AND%20status%20%3D%20Open%20AND%20component%20%3D%20REST) (not always properly assigned)

# Spring Model View Controller (MVC)

Here is a code example, showing annotations to define REST API, these annotations will work with our existing applicationContext.xml approach:

````
    /**
     * API endpoint to get details on a specific layer
     * @param wsName The workspace name
     * @param name The layer name
     * @param req The HTTP request
     * @return The layer, encoded as a JSON object
     */
    @RequestMapping(value="/{wsName}/{name:.+}", method = RequestMethod.GET)
    public @ResponseBody JSONObj get(@PathVariable String wsName, @PathVariable String name, HttpServletRequest req) {
````

Pros:

- Annotations are easier to maintain
- Spring MVC converter can use still use our XStream (XML) and XStream+Jettison (JSON) output directly

Cons:

- Spring MVC converter can use still use our XStream (XML) and XStream+Jettison (JSON) output directly

# REST Documentation

The existing documentation is written in RST:

- http://docs.geoserver.org/latest/en/user/rest/api/workspaces.html

This documentation 

## Sphinx Documentation

(See discussion on GEOS-XXX)

## Automated Documentation Generation

There are a number of tools available for Spring MVC:

* https://github.com/swagger-api/swagger-core/wiki/Annotations-1.5.X
* http://raml.org

A swagger "document" describes a REST interface:

* Can be used to generate Spring MVC (if you are making a new API from scratch)
* Can be used to generate human readable documentation 
* There are editors http://editor.swagger.io/

The "document" can be play tested, there are open source tools you can use to try out sample requests prior to code generation/documentation.

For our purposes a swagger "document" can be generated from annotations (the spring-fox extension is widely used can read spring mvc annotations, and has extra annotations for descriptions):

````
    /**
     * API endpoint to get details on a specific layer
     * @param wsName The workspace name
     * @param name The layer name
     * @param req The HTTP request
     * @return The layer, encoded as a JSON object
     */
    @RequestMapping(value="/{wsName}/{name:.+}", method = RequestMethod.GET)
    public @ResponseBody JSONObj get(@PathVariable String wsName, @PathVariable String name, HttpServletRequest req) {
````

Pros:
- we have been able to work with annotations for process definition

Cons:
- is swagger / spring-fox extension stable enough for geoserver (will it be around in five years)
- the code gets cluttered and ugly
