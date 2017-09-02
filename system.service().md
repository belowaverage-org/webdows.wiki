### Details
This class allows a service to be generated and managed with its underlying methods.

A service in Webdows is a program or JS file that is run on an interval.
When the JS file is ran, the service object generated from creating this class will
be injected into the code that is ran.

For example, this file "test.js" will increment the "service.count" property every time the service runs on its interval.
```javascript
if(typeof service.count !== 'number') {
	service.count = 0;
}
console.log(service.count++);
```
The code will output as shown:

![](https://raw.githubusercontent.com/krisdb2009/webdows-docs/master/images/chromeeServiceTestjs.PNG)

Services are also useful since they are registered in the registry. So next time Webdows starts, the service will be created under the same ID, interval, and path.
