## How Koop works

Koop is a distributed node.js package. This means it relies on external repositories to add handlers (providers in koop lingo) to external various APIs like Github or Socrata. The primary reason for this is that Koop itself knows nothing about the API it's requesting data from; all the code that is custom to an api is contained within a separate repo, keeping Koop's center abstract.

However, this presents some difficulties when deploying Koop for use in either Development or Production. Simply put it means that you have to install Koop plus at least one other package (via `npm install`).

This document is a place to capture the process of just one potential path for deploying Koop to Heroku.

## Steps

### 1. Clone koop

```bash
git clone git@github.com:Esri/koop.git
```

### 2. Install providers

Enter the koop project directory and install some [providers](Koop-Providers-(an-ecosystem)).

```bash
cd koop

# install github
npm install https://github.com/chelm/koop-github/tarball/master --save

# install gist
npm install https://github.com/chelm/koop-gist/tarball/master --save
```

The ``--save`` option should add the providers you installed to your `package.json` file.


### 3. Commit your changes

```bash
git commit -a -m 'add providers to package.json'
```

### 4. Set 'origin' to your own repository

```bash
git remote set-url origin git@github.com:{yourname}/{your-koop-deploy-repo}.git
git push -u origin master # don't forget to push your changes
```

### 5. Create a heroku app

Currently koop requires [mapnik](http://mapnik.org/), so it needs to be deployed to heroku's cedar-14 stack.

```bash
heroku create --stack cedar-14
```

### 6. Deploy to heroku

```bash
git push heroku master
```
