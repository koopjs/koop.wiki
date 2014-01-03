## Goal 
Production ready server that can support the various needs of a wide base of Esri customers.

## Version 1.0 Requirements

* 1. Provide a platform for adapting nearly any geospatial API into FeatureService 
* 2. Access Esri FeatureServices as GeoJSON 
* 3. Ability to generate Thumbnails on top of output from a GeoServices REST Query
* 4. Production ready public instance

### Status 

#### Extensible Platform (1)
This is done and is in a solid state. Its very easy to adapt nearly any API that has "geo" data. Koop provides as a solid set of examples out of the box (Github, Gist, AGOL, and Socrata). Its very easy to build new adapters following the examples provided. 

#### FeatureServices as GeoJSON (2)
This is complete. All services that are exposed within koop use geojson as a standard interchange format. 

#### Thumbnails (3)
Currently in development. Thumbnails are very close (2 dev days) to being ready for prime time. Tasks left to complete include: 
  
  * Caching of images and expiration of images once data caches have expired. 
  * Better default styling of thumbnails 
  * Adapt thumbnail extents to the data provided and how to handle caching of arbitrary extent images (maybe not needed) 

### Production (4) 
Production hosting is by far the biggest concern at this point only because it hasn't been deeply thought about. We need to come up with a plan for benchmarking services and understanding load, as well as what options exist for production deployment. 

* Does Redlands need to deploy/maintain a instance Koop? 
* Is the Docker based deployment satisfactory? 
* What about analytics?   

     