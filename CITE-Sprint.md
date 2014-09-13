Checkout the cite tests from:

 * https://github.com/opengeospatial/teamengine

Reference:

 * http://ares.boundlessgeo.com/jenkins/view/geoserver-cite/
 * http://cite.opengeospatial.org/teamengine/
 * http://docs.geoserver.org/2.0.0/developer/release-guide/index.html#cite-testing


Sprint goals:

1. Get more developers set up with CITE 
   
   Andrea will send you a WAR, Justin is going to try and get it building for everyone.

2. Run tests, find bug, fix GeoServer or report issue to CITE Team Engine

Environment:

 * Cite Tests run as a web app (manual run tests) or run as a batch file (for nightly builds)
 * Run GeoServer with a specific "cite" data directory (has the sample data cite tests expect)

Manually running tests (from the cite web app):

1. login create, create session
2. Select organisation, specification, version, revision
3. It will ask you few questions (example current update sequence 19, higher is 20, lower is 18)
3. Run: Beep Boop Click
4. Get an HTML page / report with pass fail details

Notes:

 * WMS test asks interactive questions! Everything else is automatic
 * We do not run all the tests (example WFS 1.1 but not WFS 2.0)
 * Some of the "tests" are strange (DEM results as a stack of cards, one for each elevation)
