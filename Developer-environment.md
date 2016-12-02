CloudStorm uses the Grunt front end automation tool.

## Before you start
You'd need the following installed if you want to run the Grunt task. 
* `Ruby`
* `RubyGems` and the following gems: `HAML`, `SASS`
* `Node`

## Installation
```
git clone https://github.com/cloudstorm/cloudstorm.git 
cd cloudstorm
sudo npm -g install grunt-cli karma bower
npm install
```

## How to build and run the project
1. Run `grunt` command in the folder where you just cloned CloudStorm.
  This will do a fresh build from source, compile the needed files for distribution as well as put a sample app in the complied directory (`/bin`).  

  A simple http server is also started.  
  You can access the sample app on `http://localhost:8000/sample.html`.

  > If you want the sample app to be published on another port you can use the `--port` command line argument to specify the port (e.g.: `grunt --port=1234`).

1. In another terminal window, run `grunt watch` and keep the window running.
  This process will make sure that whenever you change a file in the `/src` folder, everything is automatically rebuilt / compiled as needed.
  > Install the LiveReload browser extension and **the sample app will automatically reload in the browser**, should you change any file in the `/sample` folder (as long as the `grunt watch` process is running).

## Releasing a new version
1. `grunt release` will increment the patch version, commit the repo, create a tag and push to origin
[See other available commands](https://github.com/vojtajina/grunt-bump#usage-examples)
1. `grunt cdn` will upload to AWS S3, our CDN (see `aws.config.js.sample` for how to set it up)
1. `grunt deploy` will do 1+2