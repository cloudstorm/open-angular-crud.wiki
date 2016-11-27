# Developer environment

CloudStorm uses the Grunt front end automation tool.

## Before you start
You'd need the following installed if you want to run the Grunt task. 
* `Ruby`
* `RubyGems` and the following gems: `HAML`, `SASS`
* `Node`
 
Grunt will complain if something is missing.

## Installation
```
git clone https://github.com/cloudstorm/cloudstorm.git 
cd cloudstorm
sudo npm -g install grunt-cli karma bower
npm install
bower install
```

## How to build and run the project
1. Run `grunt` command in the folder where you just cloned CloudStorm.
  This will do a fresh build from source, compile the needed files for distribution as well as put a sample app in the complied directory (`/bin`).  

  A simple http server is also started.  
  You can access the sample app on `http://localhost:8000/sample/sample.html`.

1. In another terminal window, run `grunt watch` and keep the window running.
  This process will make sure that whenever you change a file in the `/src` folder, everything is automatically rebuilt / compiled as needed.
  > If you a have LiveReload browser extension installed, the sample app will automatically reload in the browser, should you change any file in the `/sample` folder as long as the `grunt watch` process is running.