## How Koop works

Koop is distributed node.js package. This means it relies on external repositories to add handlers to external APIs. The primary reason for this is that Koop itself knows nothing about the API it's requesting data from; all the code that is custom to an api is contained within a separate repo, keeping Koop's cleaner. 

However, this presents some difficulties when deploying Koop for use in either Development or Production. Simply put it means that you have to install Koop plus at least one other package (via `npm install`).

This document is a place to capture the process of just one potential path for deploying Koop: to Heroku.

## Steps 

1. From within your clone or fork of Koop issue: 
 
  ```heroku apps:create -b https://github.com/mojodna/heroku-buildpack-gdal.git```

This command will create a new heroku application using @mojodna's GDAL buildpack. 

2. git push heroku master

## and watch the deps fail to install... :) 
 