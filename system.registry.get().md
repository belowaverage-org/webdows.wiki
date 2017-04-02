### Details
This method will return an **object** or **string** from a specified registry location.


### Arguments

_mixed_ = system.registry.set(_string_ **keyPath**);

**keyPath**: The key path used to specify a registry location.<br>

### Examples

```javascript
//Setting a string
system.registry.set('HKEY_LOCAL_WEBDOWS/explorer/theme', 'webdows');

```

```javascript
//Setting an object
var object = {
    this: {
         that: 'awsome',
           is: 'Cool'
    },
    that: 'nice'
}

system.registry.set('HKEY_LOCAL_DEMONSTRATION', object);

```
