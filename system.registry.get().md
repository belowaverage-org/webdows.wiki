### Details
This method will return an **object** or **string** from a specified registry location.


### Arguments

_mixed_ = system.registry.set(_string_ **keyPath**);

**keyPath**: The key path used to specify a registry location.<br>

### Examples

```javascript
//Setting an object
var object = {
    this: {
         that: 'awsome',
           is: 'Cool'
    },
    that: 'nice'
}
//Placing object in registry
system.registry.set('HKEY_LOCAL_DEMONSTRATION', object);

//Getting object back from registry
var data        = system.registry.get('HKEY_LOCAL_DEMONSTRATION');
var dataFilter  = system.registry.get('HKEY_LOCAL_DEMONSTRATION/this');
var dataFilter2 = system.registry.get('HKEY_LOCAL_DEMONSTRATION/this/is');

/*
data == {
    this: {
         that: 'awsome',
           is: 'Cool'
    },
    that: 'nice'
}

dataFilter == {
    that: 'awsome',
      is: 'Cool'
}

dataFilter2 == 'Cool'
*/