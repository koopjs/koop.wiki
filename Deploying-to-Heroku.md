## How Koop works

Koop is a distributed node.js package. This means it relies on external repositories to add handlers (providers in koop lingo) to external various APIs like Github or Socrata. The primary reason for this is that Koop itself knows nothing about the API it's requesting data from; all the code that is custom to an api is contained within a separate repo, keeping Koop's center abstract. 

However, this presents some difficulties when deploying Koop for use in either Development or Production. Simply put it means that you have to install Koop plus at least one other package (via `npm install`).

This document is a place to capture the process of just one potential path for deploying Koop to Heroku.

## Steps 

1. Clone koop 

    ```
    git clone git@github.com:Esri/koop.git
    ```

2. Enter the koop project directory and install some providers

    ```
    cd koop

    # install github 
    npm install https://github.com/chelm/koop-github/tarball/master --save 

    # install gist 
    npm install https://github.com/chelm/koop-gist/tarball/master --save
    ```

3. Update the `package.json` to include the providers you are interested in
    ```
    ...
    "git-rev": "~0.2.1",
    "koop-github": "https://github.com/chelm/koop-github/tarball/master",
    ...
    ```

4. Point 'origin' at your own repository (and push your changes)

    ```
    git remote set-url origin git@github.com:{yourname}/{your-koop--deploy-repo}.git
    git commit -a -m 'commit the changes to the package.json file from step 2'
    git push -u origin master
    ```

5. Create a heroku app

    ```
    heroku create --stack cedar-14
    git push heroku master 
    ```
