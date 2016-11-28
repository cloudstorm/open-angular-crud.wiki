### Nothing (apart from a dark shadow) shows up when I click "NEW"
Add `height: 100%` to `body` in your app's CSS,

## Browser errors

### _Error: [$injector:unpr] Unknown provider: randomResourceProvider <- randomResource_
* Make sure your resource descriptor is properly set up
* Make sure that your resource is registered in your resource module:
```javascript
  angular.module('cloudStormSample.resources', [ 
    'cloudStormSample.resources.random'  
  ])
```
***
### GET http://localhost:35729/livereload.js net::ERR_CONNECTION_REFUSED
LiveReload service is not running.  
Run `grunt watch` in a new Terminal window.  
(the watch task starts the live reload service)