### Details
This method will load in scripts via ajax, cache them, then execute them.

### Arguments

system.loader(_string_ **Path**, _function_ **Callback**);

**Path**: Path of the script to be executed.<br>
**Callback** _Optional_: Function to be called when method is finished.


### Example
```javascript
/* /folder/script.js Contents
console.log('I have been loaded, and cached.')
*/


var path = '/folder/script.js';

system.loader(path, function() {
    console.log('Done');
});


/* Console Log
I have been loaded, and cached.
Done
*/
```