## Koop 1.0  
Koop 1.0 will be a stable, production ready platform that can support the various needs of a wide base of Esri customers as well as support the development needs of external developers working towards integration with the Esri Platform.

Currently Koop is still considered an in development prototype. This document outlines what needs to happen to make koop ready for version 1.0

## Requirements / Tasks 

* Architecture/API Documentation
  * Koop needs thorough documentation on everything from it's deployment capabilities, code structure, and it's API.
  * This will take the shape of both supporting wiki pages, an updated readme and separate documentation file (TBD)

* Deployment on heroku 
  * It's not just that Heroku is the target for koop deployments but rather that Heroku represents something that is currently not possible and making it possible will improve the overall quality of the koop project. To make this happen Nate Goldman has made a repo and issue (https://github.com/ngoldman/koop-deploy/issues/1) that highlight *high priority* changes: 
  * Koop should not use the global namespace but rather hang core helper classes off koop-server to be required specifically when needed. (semi-significant change to providers)
  * Make the file system Cache (for exports and tiles optional)
    * To do this we'll need to centralize a bunch of logic for writing to places like s3 and have it check the config to see if its been enabled. 
  * Also make logging optional 
  * Follow a clean versioning strategy for koop-server as follows: 
    * 0.1.0 (master)
    * branch (n) features
    * merge (n) features into version branch (major.minor.patch)
    * merge version branch into master
    * tag & release
    * deploy to npm
  * 'npm install && npm start' should start the server out of the box
  * use JSON config instead of YAML
  
