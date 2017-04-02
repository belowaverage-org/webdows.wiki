### Details
This method will set _mixed_ data into a specified registry location.


### Arguments

system.registry.set(_string_ **keyPath**, [_mixed_ **data**]);

**keyPath**: The key path / filter used to specify a registry location.<br>
**data**: A string / Integer / Object that is being stored.<br>

_If the data argument is missing, the given keyPath will be erased_

### Examples

Setting a string

```javascript
//Setting a string
system.registry.set('HKEY_LOCAL_WEBDOWS/explorer/theme', 'webdows');

```
![](https://raw.githubusercontent.com/krisdb2009/webdows-docs/22a1431cdca8f333f96c0c7887e488a22d05e95d/images/reg1.PNG)

Setting an object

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

Removing a registry object

```javascript
//Running this method will remove what was done in the previous example.
system.registry.set('HKEY_LOCAL_DEMONSTRATION');
```