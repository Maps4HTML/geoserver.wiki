This activity completes the transition to the ResourceStore API.

## File References

This work is ongoing, Niels will have a pull request.

The following file references will be maintained:

* Log Files
* GeoWebCache directory
* File upload (
* Spatial data (shapefiles, geotiff, h2 databases)
* Default H2 databases (default for JDBCConfig, Embedded GeoFence, Monitor Extension)

## Data Directory References

When using a ResourceStore access to the GEOSERVER_DATA_DIRECTORY is no longer required, and can instead be used as a "cache" of ResourceStore content.
