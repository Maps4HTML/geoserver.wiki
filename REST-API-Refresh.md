# REST API

The REST API for GeoServer is popular, but not well maintained, collecting a large number of outstanding bugs. Many of these complain about functionality and lack of documentation. The large number of bugs (API called correctly but produced an error) may be producing more requests for documentation (developer assumed they called it incorrectly, and asks for improved documentation with an example that works).

Internally the REST API is written using an early java library called "restlet" (http://restlet.com/). There is a desire to migrate to spring rest api which is annotation driven and better supported. The risk in performing a migration to Spring MVC is introducing more bugs than are fixed. This is somewhat offset by having a larger pool of developers familiar with the codebase and the technologies used.

## Rough plan:

### Styles Conversion Notes
As part of preparation for this a dry run was done converting the Styles endpoints to Spring MVC. Notes and results from that dry run can be found here:

https://github.com/geoserver/geoserver/wiki/REST-Refresh-Notes-and-Tips

### Create gs-rest-ng

* Create a rest-ng module (alongside existing rest, restconfig, importer-rest, ....)

  * Module based on Spring MVC - see simple  [PrjController.java](https://github.com/boundlessgeo/suite/blob/master/geoserver/webapp/src/main/java/com/boundlessgeo/geoserver/api/controllers/ProjController.java) example and complex [LayerController.java](https://github.com/boundlessgeo/suite/blob/master/geoserver/webapp/src/main/java/com/boundlessgeo/geoserver/api/controllers/LayerController.java) example.
  * Set up converters/encoders for resources

### Migrate existing rest functionality

* Migrate core functionality
  * rest
  * restconfig
  * gwc compatibility
    * gwc-sqlite (currently uses mvc, multiple mvc contexts are problematic)
* Migrate extensions
  * appschema
  * monitor-core
    * monitor-hibernate
  * xslt
  * importer
* Migrate community modules (where viable)
  * authkey
  * script
  * colormap
  * rest-ext
  * jms-geoserver
  * rest-upload
  * geofence
  * sldservice
  * geogig
  * backuprestore
    * backuprestore-rest
    * backuprestore-ext
  * notification
* Test cases should remain unchanged 

### Audit functionality against GUI
* shortlist missing functionality for proposal and implementation (examples recalculate feature type columns, rest layer bounds from SRS boudns, ...)

### Documentation
* Set up documentation team operating concurrently, capturing each resource as it is completed
* Go for a resource description, json and xml example, example of each kind of request (GET, PUT, POST, DELETE) as appropriate. See [mapbox example](https://www.mapbox.com/api-documentation/?language=cURL#styles) and [example](https://github.com/boundlessgeo/suite/wiki/Layers-API boundless).
* Consider auto generating example output from test case (see [spring-restdocs](https://projects.spring.io/spring-restdocs/) )


***


This activity will require quite a bit of people (all hands on deck).

Reference:

* [Searching for REST](https://osgeo-org.atlassian.net/issues/?jql=project%20%3D%20GEOS%20AND%20status%20%3D%20Open%20AND%20component%20%3D%20REST)
* [Searching for Module](https://osgeo-org.atlassian.net/issues/?jql=project%20%3D%20GEOS%20AND%20status%20%3D%20Open%20AND%20component%20%3D%20REST) (not always properly assigned)

# Migrate from Restlet to Spring Model View Controller (MVC)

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

And there is an outstanding bug to "improve" the documentation [GEOS-7931](https://osgeo-org.atlassian.net/browse/GEOS-7931).

## Sphinx Documentation

The existing documentation is written in RST, reviewing the 70+ REST API tickets documentation fixes may close a large portion of them (as many of are due to documentation confusion).

- api reference: http://docs.geoserver.org/latest/en/user/rest/api/workspaces.html

The MapBox REST API provides a good template with info / curl example / request / response.
Compare:

* https://www.mapbox.com/api-documentation/#datasets
* http://docs.geoserver.org/latest/en/user/rest/api/datastores.html

Approach:

1. Review the [REST API](https://osgeo-org.atlassian.net/issues/?jql=project%20%3D%20GEOS%20AND%20status%20in%20(Open%2C%20Reopened)%20AND%20component%20%3D%20REST%20ORDER%20BY%20created%20DESC%2C%20issuetype%20ASC) tickets and prioritize what to focus on for rest api docs.

2. Decide if we should document the protocol in RST by hand, or if we can use a documentation generator.
  
   * RST: Refactor current REST API content into a more approachable presentation for each REST Endpoint (syntax, resource structure (xml,json), supported request types, response types/codes)
  * Documentation Generation: link from user manual
 
3. In both cases we will need to maintain specific REST API examples in the user manual, goal is to have cut and paste examples.

   * We will have to decide what to do with the more complex examples that use several different endpoints. They can probably remain in a dedicated examples section, or broken out into a tutorial.

## REST API Examples

The user manual includes some examples directly:

- api example curl: http://docs.geoserver.org/latest/en/user/rest/examples/curl.html#adding-a-new-workspace
- api example php: http://docs.geoserver.org/latest/en/user/rest/examples/php.html
- api example ruby: http://docs.geoserver.org/latest/en/user/rest/examples/ruby.html

And library examples are available online:

- python gsconfig examples: http://boundlessgeo.github.io/gsconfig/model.html#working-with-workspaces (we could link better)
- java geoserver manager: https://github.com/geosolutions-it/geoserver-manager/wiki/Various-Examples (we could link better)
- java gsrcj: https://code.google.com/archive/p/gsrcj/wikis/Quickstart.wiki

## Automated Documentation Generation

There are a number of tools available for Spring MVC:

* https://github.com/swagger-api/swagger-core/wiki/Annotations-1.5.X
* http://raml.org

### Swagger 

A swagger "document" describes a REST interface:

* Can be used to generate Spring MVC (if you are making a new API from scratch)
* Can be used to generate human readable documentation 
* There are editors http://editor.swagger.io/

The "document" can be play tested, there are open source tools you can use to try out sample requests prior to code generation/documentation.

For our purposes a swagger "document" can be generated from annotations (the spring-fox extension is widely used can read spring mvc annotations, and has extra annotations for descriptions):

**Choose Spring-fox Annotations?**

Pros:
- we have been able to work with annotations for process definition

Cons:
- is swagger stable enough for geoserver (will it be around in five years)
- is spring-fox stable enough for geoserver (will it be around in five years)
- the code gets cluttered and ugly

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

**Choose Swagger Document?**

The following example can be cut and pasted into the http://editor.swagger.io/ allowing you to play test the api and the doc generation.

Pros:
- easy to edit and update the docs
- go go gadget code generation

Cons:

- is swagger stable enough for geoserver (will it be around in five years)

````
swagger: '2.0'
info:
  version: 1.0.0
  title: GeoServer REST API
  description: |
    **This example is for the workspace rest api endpoint**

    You can try all HTTP operation described in this Swagger spec.
    
    Find source code of this API [here](https://github.com/mohsen1/petstore-api)
host: petstore-api.herokuapp.com
basePath: /
schemes:
  - http
  - https
consumes:
  - application/json
  - text/xml
produces:
  - application/json
  - text/xml
  - text/html
paths:
  /geoserver/rest/workspaces:
    get:
      parameters:
        - name: limit
          in: query
          description: number of workspaces to list
          type: integer
          default: 10000
          minimum: 1
          maximum: 10000
      responses:
        200:
          description:  List all workspaces
          schema:
            title: Workspaces
            type: array
            items:
              $ref: '#/definitions/WorkspaceList'
    post:
      parameters:
        - name: workspace
          in: body
          description: The workspace XML or JSON you want to post
          schema:
            $ref: '#/definitions/Workspace'
          required: true
      responses:
        200:
          description: Make a new pet
    put:
      parameters:
        - name: workspace
          in: body
          description: The workspace XML or JSON you want to post
          schema:
            $ref: '#/definitions/Workspace'
          required: true
      responses:
        200:
          description: Updates the workspace
  /geoserver/rest/workspaces/{workspaceId}:
    get:
      parameters:
        - name: workspaceId
          in: path
          type: string
          description: ID of the workspace
          required: true
      responses:
        200:
          description: Sends the workspace with workspace Id

definitions:
  WorkspaceList:
    type: array
    items: 
      $ref:  '#/definitions/WorkspaceListItem'
  WorkspaceListItem:
    type: object
    required: [name,href]
    properties:
      name:
        type: string
      href:
        type: string
      default:
        type: boolean
  Workspace:
    type: object
    required: [name,dataStores,coverageStores,wmsStores]
    properties:
      name:
        type: string
        description: name of workspace
      default:
        type: boolean
      dataStores:
        type: string
      coverageStores:
        type: string
      wmsStores:
        type: string
````

Here is what that looks like:

![swagger editor example for workspace](https://raw.githubusercontent.com/wiki/geoserver/geoserver/swagger-editor.png)

### RAML

More information needed.