## How Koop works

Koop is a distributed node.js package. This means it relies on external repositories to add handlers (providers in koop lingo) to external various APIs like Github or Socrata. The primary reason for this is that Koop itself knows nothing about the API it's requesting data from; all the code that is custom to an api is contained within a separate repo, keeping Koop's center abstract.

However, this presents some difficulties when deploying Koop for use in either Development or Production. Simply put it means that you have to install Koop plus at least one other package (via `npm install`).

This document is a place to capture the process of just one potential path for deploying Koop to Heroku.

## Steps

### 1. Create a new local repository

```bash
mkdir mykoop
cd mykoop
git init
```
### 2. Create an express app which loads koop and at least one provider
this can consist of as little as two files:

package.json
```javascript
{
  "name": "mykoop",
  "main": "server.js",
  "description": "koop running on heroku",
  "readmeFilename": "README.md",
  "author": "John Q. Public <joe@agency.com> (http://yourcoolsite.com)",
  "license": "Apache 2.0",
  "dependencies": {
    "express": "~4.0.0",
    "koop": "1.0.16",
    "koop-github":"0.1.11",
    "koop-gist":"0.0.2"
  },
  "repository": {
    "type": "git",
    "url": "git://github.com/<you>/mykoop.git"
  },
  "engines": {
    "node": "0.10.x"
  }
}
```
server.js
```javascript
// create a config object that tells koop where to write data and what db to use
  var config = {
    "server": { "port": 1337 },
    "data_dir": "/usr/local/koop/",
    // "db": {
    //   "postgis": {
    //       "conn": "postgres://localhost/koopdev"
    //   }
    // }
    "db": {
        "sqlite": {
            "filename": ":memory:"
        }
    }
  };

  // pass the config to koop
  var koop = require('koop')( config ),
  github = require('koop-github');

  // register the provider with koop to bind its routes/handlers
  koop.register( github );

  // create an express app
  var express = require("express")
  var app = express();

  // add koop middleware to the express app
  app.use( koop );

  // start the express server
  app.listen(process.env.PORT || config.server.port,  function() {
    console.log("Listening at http://%s:%d/", this.address().address, this.address().port);
  });
```

### 3. Run npm install and test your app

This will lay down your dependencies locally (which can take a few minutes)

```bash
npm install
```
Afterward, you should be able to start up your node application and test it in a browser
```bash
node server.js
```
once the service is running, it should return valid GeoJSON<br>
http://localhost:1337/github/chelm/grunt-geo/forks/

### 4. Commit your changes

```bash
git commit -a -m 'this wont be the last'
```

### 5. Create a heroku app

Since koop requires [mapnik](http://mapnik.org/), it needs to be deployed to heroku's cedar-14 stack.

```bash
heroku create --stack cedar-14
```
This requires that you've installed the [Heroku CLI](https://devcenter.heroku.com/articles/heroku-command).  

### 6. Deploy to heroku

```bash
git push heroku master
```
we've seen cases where this takes a couple tries before the app is deployed successfully, but afterward you should be able to retrieve GeoJSON from your live site<br>
http://reading-rainbow-666.herokuapp.com/github/chelm/grunt-geo/forks/

### 7. (Optional) Push to Github as well

If you want to share your project with others, you can push the repository up to Github as well.

```bash
curl -u 'yourusername' https://api.github.com/user/repos -d '{"name":"mykoop"}'
git remote add origin https://github.com/username/mykoop.git
git push origin master
```