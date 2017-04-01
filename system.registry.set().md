### Details
This method will set an **object** or **string** into a specified registry location.

_This method does not return anything._

### Arguments

system.registry.set(_string_ **KeyPath**, _String/Int/Object_ **Data**);

**KeyPath**: The key path / filter used to specify a registry location.<br>
**Data**: A string / Integer / Object that is being stored.<br>

### Examples

```javascript
//Setting a string
system.registry.set('HKEY_LOCAL_WEBDOWS/explorer/theme', 'webdows');

```
![](https://raw.githubusercontent.com/krisdb2009/webdows-docs/22a1431cdca8f333f96c0c7887e488a22d05e95d/images/reg1.PNG)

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

![](https://raw.githubusercontent.com/krisdb2009/webdows-docs/master/images/reg2.PNG)