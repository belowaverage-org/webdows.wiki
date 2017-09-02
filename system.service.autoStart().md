### Details
This method will set the service's autostart key in the registry. And will make it so that this service will start next time Webdows is ran.

This method returns the previous _object_ if an argument is given.

This method will return a _true_ or _false_ depending on weather the service is set to auto-start or not.

### Arguments

_mixed_ = new system.service().autoStart(_bool_ **autoStart**);

**autoStart**: If true, the service will auto-start.<br>

### Examples

```javascript
var service = new system.service();

service.autoStart(); //This will return false

service.autoStart(true); //This will return the service object

service.autoStart(); //This will return true
```