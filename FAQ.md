### _Error: [$injector:unpr] Unknown provider: randomResourceProvider <- randomResource_
* Make sure your resource descriptor is properly set up
* Make sure that your resource is registered in your resource module:
```javascript
  angular.module('cloudStormSample.resources', [ 
    'cloudStormSample.resources.item'  
    'cloudStormSample.resources.random'  
  ])
```

***
